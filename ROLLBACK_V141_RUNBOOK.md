# V1.4.1 rollback runbook

Status: prepared only; execution requires explicit approval. No production change.

Baseline: v1.4.0 / c59265eaea63bece4d6fff640508142e6af540ea / backup/v1.4.0-before-v1.4.1. Verify all three before deployment; after deployment verify backup and tag.

If rollback is authorized, stage a single forward commit on a separate branch from current main. Restore app.js, index.html, references.js, manifest.webmanifest from baseline; remove i18n.js; replace sw.js with candidate below. Preserve other files unless independently verified necessary. Verify diff and exact expected main SHA; only then fast-forward main with separate approval, never force push. Do not change OAuth, Drive permissions, database or localStorage keys AI_DESIGN_STUDIO_V12, ADS_PROJECT_URL, ADS_V14_SHEET_URL. No clear site data. Close all production tabs/PWA, reopen online, verify version, counts, links, Google sync, then offline. Export current data if possible; latest backup was skipped, no guarantee of recovery of lost local data. Do not import if data intact (append duplicates). Mixed-version network-first risk remains until worker activation. Candidate tested with mocked install/activate only; actual rollback not executed.

## Candidate sw.js
```js
const CACHE='ads-v14-rollback-1';
const FILES=['./index.html','./app.js','./manifest.webmanifest','./references.js','./references.json','./icon-192.png','./icon-512.png'];
const SHELL=new Set(FILES.map(p=>new URL(p,self.registration.scope).href));
self.addEventListener('install',e=>e.waitUntil(caches.open(CACHE).then(c=>c.addAll(FILES.map(p=>new Request(new URL(p,self.registration.scope),{cache:'reload'}))))));
self.addEventListener('activate',e=>e.waitUntil(caches.keys().then(ks=>Promise.all(ks.filter(k=>(/^ads-v\d+-\d+$/.test(k)||k==='ads-v14-rollback-1')&&k!==CACHE).map(k=>caches.delete(k))))));
self.addEventListener('fetch',e=>{
  const r=e.request;
  if(r.method!=='GET'||!r.url.startsWith(self.registration.scope)||r.headers.has('Authorization'))return;
  if(r.mode!=='navigate'&&!SHELL.has(r.url))return;
  e.respondWith(fetch(r).catch(()=>caches.open(CACHE).then(async c=>(await c.match(r))||(r.mode==='navigate'?await c.match(new URL('./index.html',self.registration.scope).href):null)||Response.error())));
});
```
