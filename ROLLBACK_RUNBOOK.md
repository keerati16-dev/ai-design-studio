# V1.4 Rollback and Cache Transition Runbook
2026-12-11. Preparation only; no deployment authorization.

Verified production backup: five original V1.3 files match main. Release eight runtime blobs match previous QC. User reports backup 56/56 and OAuth 22/22.
## Upgrade
Freeze release commit; verify main and Pages source; publish all runtime changes in one commit/merge only after explicit approval. Wait for Pages deployment. Keep browser profile and origin. Close all production tabs/PWA windows, reopen online, verify V1.4 and data, close/reopen again to allow waiting worker activation, then test offline. Never clear site data or import into intact data. Network-first workers can serve mixed versions; stop on missing scripts or data mismatch. Do not assume reload alone activates worker.
## Rollback
On critical failure stop use and preserve data; obtain rollback approval. Restore V1.3 index, manifest and icons from backup/v1.3-before-v1.4, remove V1.4-only runtime scripts and fallback, and replace sw.js with the candidate below in one commit. Candidate deliberately differs from original worker to use a fresh cache and scoped fetch. Verify Pages, close/reopen online, verify V1.3 data, then offline. If worker still waiting, close all controlled clients; do not clear storage. Restore JSON only if data actually missing, avoid duplicate imports. Project URL separately restored if missing. Future V1.4 deployment must use fresh cache version.
## Candidate rollback sw.js (not active)
```js
const CACHE='ads-v13-2';
const FILES=['./index.html','./manifest.webmanifest','./icon-192.png','./icon-512.png'];
const SHELL=new Set(FILES.map(p=>new URL(p,self.registration.scope).href));
self.addEventListener('install',e=>e.waitUntil(caches.open(CACHE).then(c=>c.addAll(FILES.map(p=>new Request(new URL(p,self.registration.scope),{cache:'reload'}))))));
self.addEventListener('activate',e=>e.waitUntil(caches.keys().then(ks=>Promise.all(ks.filter(k=>/^ads-v\d+-\d+$/.test(k)&&k!==CACHE).map(k=>caches.delete(k))))));
self.addEventListener('fetch',e=>{
  const r=e.request;
  if(r.method!=='GET'||!r.url.startsWith(self.registration.scope)||r.headers.has('Authorization'))return;
  if(r.mode!=='navigate'&&!SHELL.has(r.url))return;
  e.respondWith(fetch(r).catch(()=>caches.open(CACHE).then(async c=>(await c.match(r))||(r.mode==='navigate'?await c.match(new URL('./index.html',self.registration.scope).href):null)||Response.error())));
});

```
## Simulation
{"precache":true,"deleted":true,"offline":true,"preview":true,"api":true,"auth":true}
Stub simulation only; not a browser lifecycle or actual rollback drill. HTTP cache, mixed-version deployment and old browser risks remain. No private IDs or user data included.
