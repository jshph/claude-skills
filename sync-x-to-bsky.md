---
allowed-tools: mcp__claude-in-chrome__tabs_context_mcp, mcp__claude-in-chrome__tabs_create_mcp, mcp__claude-in-chrome__navigate, mcp__claude-in-chrome__computer, mcp__claude-in-chrome__javascript_tool, mcp__claude-in-chrome__read_page, Bash(node:*), Bash(rm:*), Write
description: Sync X following list to Bluesky — find matching accounts and bulk follow
---

## Overview

Sync the user's X (Twitter) following list to Bluesky by:
1. Extracting all followed handles from X via browser automation
2. Matching them against Bluesky's public API (strict exact-handle matching)
3. Filtering out accounts already followed on Bluesky
4. Following all new matches via the AT Protocol API

## Step 1: Extract X following list

1. Get browser tab context via `tabs_context_mcp`
2. Navigate to `https://x.com` in an existing or new tab
3. Take a screenshot to verify the user is logged in
4. If not logged in, stop and ask the user to log in
5. Find the user's handle from the profile section (bottom-left of sidebar)
6. Navigate to `https://x.com/{handle}/following`
7. Run this auto-scroll extraction script via `javascript_tool`:

```javascript
window._followingHandles = new Set();
window._scrollDone = false;
window._lastCount = 0;
window._staleRounds = 0;

function collectHandles() {
  const cells = document.querySelectorAll('[data-testid="UserCell"]');
  cells.forEach(cell => {
    const allLinks = cell.querySelectorAll('a[role="link"]');
    for (const link of allLinks) {
      const href = link.getAttribute('href');
      if (href && href.match(/^\/[a-zA-Z0-9_]+$/)) {
        const spans = link.querySelectorAll('span');
        for (const span of spans) {
          const text = span.textContent.trim();
          if (text.startsWith('@') && text.length > 1 && !text.includes(' ')) {
            window._followingHandles.add(text.substring(1));
            break;
          }
        }
      }
    }
  });
  return window._followingHandles.size;
}

async function autoScroll() {
  while (!window._scrollDone) {
    collectHandles();
    const currentCount = window._followingHandles.size;
    if (currentCount === window._lastCount) {
      window._staleRounds++;
      if (window._staleRounds >= 8) { window._scrollDone = true; break; }
    } else {
      window._staleRounds = 0;
      window._lastCount = currentCount;
    }
    window.scrollBy(0, 800);
    await new Promise(r => setTimeout(r, 400));
  }
  window._extractionResult = [...window._followingHandles];
  console.log('EXTRACTION_DONE: ' + window._followingHandles.size);
  return window._followingHandles.size;
}

autoScroll();
'Auto-scroll started...'
```

8. Wait ~30-40 seconds, then poll `window._scrollDone` and `window._followingHandles.size` until done
9. Retrieve handles in batches of 50 using `window._extractionResult.slice(start, end).join('|')`

## Step 2: Get Bluesky session

1. Navigate to `https://bsky.app` in a second tab
2. Verify the user is logged in (screenshot)
3. Extract session info via `javascript_tool`:

```javascript
const storage = JSON.parse(localStorage.getItem('BSKY_STORAGE'));
const accounts = storage?.session?.accounts || [];
// Find the active account (usually the first with an accessJwt)
const account = accounts.find(a => a.accessJwt);
JSON.stringify({ accessJwt: account?.accessJwt, did: account?.did, handle: account?.handle, service: account?.service })
```

4. Store the `did`, `accessJwt`, and `service` URL for later use

## Step 3: Match and follow

Write a single Node.js script to `/tmp/bsky-sync.mjs` that does everything:
- Takes the X handles as a hardcoded array
- Searches Bluesky's public API (`app.bsky.actor.searchActorsTypeahead`) for each
- Uses strict matching: only accepts exact handle matches (case-insensitive, ignoring underscores/hyphens) or display name exact matches (for handles >= 5 chars)
- Fetches the user's existing Bluesky follows via `app.bsky.graph.getFollows` to avoid duplicates
- Follows all new matches via `com.atproto.repo.createRecord` with collection `app.bsky.graph.follow`
- Handles rate limiting (200ms delay between searches, 200ms between follows)
- Handles 401 auth errors gracefully
- Prints progress and a final summary

Pass the access JWT via environment variable `BSKY_JWT`.

Here is the script template:

```javascript
import fs from 'fs';

const DID = '<user_did>';
const SERVICE = '<service_url>';
let ACCESS_JWT = process.env.BSKY_JWT;
const BSKY_API = 'https://public.api.bsky.app/xrpc';

const xHandles = [/* all handles from step 1 */];

async function sleep(ms) { return new Promise(r => setTimeout(r, ms)); }

// --- MATCHING ---
async function strictSearch(xHandle) {
  const xClean = xHandle.toLowerCase().replace(/_/g, '');
  try {
    const resp = await fetch(`${BSKY_API}/app.bsky.actor.searchActorsTypeahead?q=${encodeURIComponent(xHandle)}&limit=10`);
    if (!resp.ok) {
      if (resp.status === 429) { await sleep(5000); return strictSearch(xHandle); }
      return null;
    }
    const data = await resp.json();
    for (const actor of (data.actors || [])) {
      const bskyHandleFull = actor.handle.toLowerCase();
      const bskyHandleBase = bskyHandleFull.replace(/\.bsky\.social$/, '').replace(/\.[^.]+\.[^.]+$/, '').replace(/\.[^.]+$/, '');
      const bskyClean = bskyHandleBase.replace(/_/g, '').replace(/-/g, '');
      const displayName = (actor.displayName || '').toLowerCase().replace(/\s/g, '').replace(/_/g, '');
      if (bskyClean === xClean) return { xHandle, bskyHandle: actor.handle, bskyName: actor.displayName || '', did: actor.did, matchType: 'exact_handle' };
      if (displayName === xClean && xClean.length >= 5) return { xHandle, bskyHandle: actor.handle, bskyName: actor.displayName || '', did: actor.did, matchType: 'display_name' };
    }
    return null;
  } catch { return null; }
}

console.log(`Searching ${xHandles.length} handles...`);
const matches = [];
for (let i = 0; i < xHandles.length; i += 10) {
  const batch = xHandles.slice(i, i + 10);
  const results = await Promise.all(batch.map(h => strictSearch(h)));
  for (const r of results) { if (r) matches.push(r); }
  if ((i + 10) % 100 === 0 || i + 10 >= xHandles.length) console.log(`Search: ${Math.min(i + 10, xHandles.length)}/${xHandles.length} | Matches: ${matches.length}`);
  await sleep(200);
}

// --- FILTER EXISTING FOLLOWS ---
async function getFollows(did) {
  let cursor = '';
  const follows = new Set();
  while (true) {
    const url = `${BSKY_API}/app.bsky.graph.getFollows?actor=${did}&limit=100${cursor ? '&cursor=' + cursor : ''}`;
    const resp = await fetch(url);
    const data = await resp.json();
    for (const f of data.follows || []) follows.add(f.did);
    if (!data.cursor) break;
    cursor = data.cursor;
  }
  return follows;
}

const existing = await getFollows(DID);
const toFollow = matches.filter(m => !existing.has(m.did));
console.log(`\nMatches: ${matches.length} | Already following: ${matches.length - toFollow.length} | New: ${toFollow.length}`);

// --- FOLLOW ---
let succeeded = 0, failed = 0;
const errors = [];
for (let i = 0; i < toFollow.length; i++) {
  const account = toFollow[i];
  try {
    const resp = await fetch(`${SERVICE}/xrpc/com.atproto.repo.createRecord`, {
      method: 'POST',
      headers: { 'Authorization': `Bearer ${ACCESS_JWT}`, 'Content-Type': 'application/json' },
      body: JSON.stringify({ repo: DID, collection: 'app.bsky.graph.follow', record: { '$type': 'app.bsky.graph.follow', subject: account.did, createdAt: new Date().toISOString() } })
    });
    if (resp.ok) { succeeded++; }
    else if (resp.status === 401) { console.error(`Auth expired at #${i + 1}. Followed ${succeeded}.`); break; }
    else { failed++; const e = await resp.json().catch(() => ({})); errors.push({ handle: account.bskyHandle, error: e.message || resp.status }); }
  } catch (e) { failed++; errors.push({ handle: account.bskyHandle, error: e.message }); }
  if ((i + 1) % 25 === 0 || i === toFollow.length - 1) console.log(`Follow: ${i + 1}/${toFollow.length} | OK: ${succeeded} | Failed: ${failed}`);
  await sleep(200);
}

console.log(`\n=== DONE ===\nFollowed: ${succeeded}\nFailed: ${failed}`);
if (errors.length) errors.forEach(e => console.log(`  @${e.handle}: ${e.error}`));
```

Run it with: `BSKY_JWT="<token>" node /tmp/bsky-sync.mjs`

## Step 4: Clean up

After the script completes, delete the temp file:
```
rm /tmp/bsky-sync.mjs
```

Report the final summary to the user: how many X handles were extracted, how many matched on Bluesky, how many were newly followed, and how many failed.

## Important notes

- Always verify the user is logged into BOTH X and Bluesky before starting
- The Bluesky access JWT expires in ~2 hours — if the script fails with 401, re-extract the JWT from the browser and retry
- The Bluesky public search API is CORS-restricted — searches must run via Node.js, not from the X tab
- Ask the user for confirmation before executing the follow step
