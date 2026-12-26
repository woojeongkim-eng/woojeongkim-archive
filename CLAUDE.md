# woojeongkim-archive — Kim Woojeong Portfolio Archive

Static single-file site (`index.html` + `support.js` + `uploads/`) built with a custom component framework (`class Component extends DCLogic`, `sc-if`/`sc-for` template tags). No build step — `index.html` is served as-is. Sibling project to the `woojeong.kim` ("Signature") repo — same underlying template, but this version gates the project/career sections behind a passcode lock screen.

## Hosting

- Live site: https://woojeongkim-archive.vercel.app/ (Vercel auto-deploys on every push to `main`)
- GitHub Pages is configured in the README but not actually used as the live URL — check before assuming it's live there.
- Sibling repo: `woojeongkim-eng/woojeong.kim` ("Signature"), live at https://woojeongkim-portfolio.vercel.app/ (not `woojeong-kim.vercel.app` — that old URL 404s now). The user (woojeongkim-eng) typically wants changes applied to **both** repos — always ask/confirm scope ("archive만 / portfolio만 / 둘 다") before assuming one vs both.

## Known history / past fixes (don't redo or regress these)

1. Non-ASCII filenames broke on macOS Safari (404s). Some folders/files with Korean text, spaces, or accents were renamed to ASCII-safe names (e.g. `Pure Glacé` to `Pure-Glace`, `portre_5304 (배경 수정).jpg` to `portre_5304-baegyeong-sujeong.jpg`, romanized video filenames). Note: this repo's rename pass was less complete than woojeong.kim's — e.g. `The Atelier` folder still has the space/no-hyphen here, and `portre_18348_blur.JPG` keeps its uppercase extension (vs lowercase in the other repo). Always check the actual filename casing in `uploads/` for this repo — don't assume it matches the other repo.

2. Images were huge (~3.5GB). Compressed to ~370MB: resized to max 2000px, JPEG quality 80. Compress any newly added raw images the same way before committing.

3. Three gallery entries were silently dropped from the very first deploy (Tint Glow Jour / Pure Layer Cushion Glow / Pure Glacé — `photo-16/17/18`), even though their images were already in `uploads/`. Fixed by inserting just those three objects into the photo array (between `photo-15` Hand Cream Nouveau and `photo-19` Promotion) — not by overwriting the whole file. Same bug, independently, as woojeong.kim.

4. Passcode/lock screen hardening. The unlock inputs use `type="password" inputMode="numeric"` (not `type="tel"`), and `enterProject` / the home rolling timer are gated so they pause while a lock screen (`showProjectLock` / `showCareerLock`) is open. Fresh exports from the design tool regress both of these — watch for it.

5. Added a 4th archive tab: `MODEL` (mediaTypes went from `['photo','video','ai']` to `['model','photo','video','ai']`; mediaLabels/archiveCategoryDesc got a `model` entry). 14 model-shoot folders live in `const realModelFolders = [...]`, inserted right before `const archiveFoldersAll = ...` and concatenated in (`.concat(realModelFolders)`). Images are compressed the same way as everything else and live in `uploads/model/`, named `<product-slug>-<n>.jpg` (slug = English product title in kebab-case, not romanized Korean — e.g. `bare-color-balm-ad-1.jpg`, `soft-filter-powder-pact-03.jpg`). Source raws are on the user's Desktop at `모델컷 최종본/`.

6. Folder cover-photo override: every folder-thumbnail construction (`realAiFolders`, `photoRealFolders`, `realModelFolders`, `videoRealFolders`) reads `enc(f.previewImage || f.media[0].src)` — so a folder object can carry an optional `previewImage: 'uploads/.../file.jpg'` to pin its grid-listing thumbnail to something other than the first media item, without reordering `media`. Originally only used by the AI folders; now wired into all four folder types. This is the mechanism to use when the user says "change category X's cover photo to Y."

7. Archive **detail-page** images used to force every photo/video into a cropped `aspectRatio: '9/16'` box (`objectFit: cover`), which badly cropped landscape photos. Fixed: the wrapping div no longer sets a fixed aspect ratio (just `width: '100%', alignSelf: 'start'` so it doesn't stretch to match the tallest item in its CSS Grid row), and the `<img>`/`<video>` use `height: 'auto'` instead of `objectFit: cover`. An `onLoad`/`onLoadedMetadata` handler checks `naturalWidth > naturalHeight` and sets `el.parentElement.style.gridColumn = 'span 2'` so landscape media renders wider instead of tiny-and-narrow or crop-cut. This logic lives inline in the `archiveImages` construction (search for `onWideLoad`) — don't reintroduce a fixed `aspectRatio` there.

## Critical gotcha: never blindly overwrite index.html

When the user hands over a fresh `index.html` export to "redeploy," do not just copy it over the existing file — it will regress everything above (non-ASCII filenames, passcode input type, lock-gating logic). Instead: diff the fresh export against the currently deployed `index.html` (or the "core files" commit) to see what's actually new. Port over only the genuinely new content, translating paths to match the already-renamed files actually sitting in `uploads/` (check exact case — see note above). Verify `uploads/` already has what's referenced before assuming anything needs re-uploading.

## Git push: no local credentials (per machine)

A fresh machine has no git credential helper / SSH key / `gh` CLI configured for GitHub, so `git push` fails with "could not read Username." Don't ask the user for a token — instead install `gh` (`brew install gh`) and run `gh auth login --hostname github.com --git-protocol https --web` in the background, relay the one-time code + https://github.com/login/device URL to the user in chat and ask them to authorize it themselves (don't click "Authorize" for them — that's an OAuth grant, which needs their explicit action). Once `gh auth status` shows logged in, run `gh auth setup-git` and normal `git clone`/`push` over HTTPS works. This is per-machine — redo it on any new computer. Use `git clone --depth 1` (shallow) when cloning; a full clone pulls the ~3.5GB history noted below and can time out.

## "포폴" vs "archive" — the user names the two repos differently than you'd guess

The user calls `woojeong.kim` "포폴"/"포트폴리오" (portfolio) and this repo "아카이브"/"archive" — as **repo/site names**. So "archive만" / "archive 포폴에" / "아카이브" = this repo only; "포폴만"/"portfolio만" = `woojeong.kim` only. When scope isn't stated, ask rather than guess.

**Current divergence:** this repo has newer Archive PHOTO/MODEL content than `woojeong.kim` — Daily Wear Mesh Cushion, White Tomato Crème Mist (both PHOTO and MODEL tabs), and the Chuseok-images-merged-into-Promotion folder only exist here so far, because the requests that added them were explicitly scoped "archive" only. If asked to bring `woojeong.kim` in sync, port the equivalent `photoRealFolders`/`realModelFolders` entries over (same `.flatMap`/thumbnail-override mechanisms already exist in both repos).

## AI-tab folders auto-split photos from videos (`realAiFolders`)

A `.flatMap()` step (search for "Photos from a shoot stay bundled") runs before the final `.map()` that builds `thumbEl`/`onOpen`: for each raw folder object, images stay bundled as one card, but each video becomes its own standalone card (so a multi-video AI folder doesn't need an extra click to reach clip 2/3). Resulting titles: `<Folder Title> · Clip N` when there's more than one video or a mixed photo+video source, `· Image` / `· Video` when exactly one of each, unchanged when the folder is already single-media. Add new AI folders as one object with a mixed-type `media` array — don't pre-split manually, the flatMap does it. (`woojeong.kim` has the identical pattern.)

Current AI-tab campaigns worth knowing about: `ai-musinsa` (MUSINSA X PORTRÉ collab — teasing clips + a promo poster image, auto-split into Image/Clip cards) and `ai-musinsa-beautyfesta` (separate single-clip folder) — both inserted before the trailing `ai-9` Promotion•Packaging folder. `ai-white-tomato-mist` (2 model-teaser clips) is pinned first in the array so it leads the AI grid.

## Folder ordering is just array order — "맨 앞으로" means reorder the literal array

`photoRealFolders`/`realModelFolders`/`realAiFolders` render in the order their objects appear in the source array (filtered by `mediaType`, no separate sort). When the user says a folder should be first/last, physically move that object's block in the array — don't add a `sortOrder` field or similar, there isn't one.

## Current decisions (don't undo without asking)

- **Passcodes are locked again** (Project page and Profile career details): `projectUnlocked`/`careerUnlocked` default to `false` in `index.html` since 2026-10-21 (user re-locked them after the job-application period). Only open them again if the user asks — resumes that link here would then show locked content to recruiters.
- Numbers on the site were reconciled with the user's resumes (the user's resumes are the source of truth and are not edited from here): supporters = 2기 / 300건+ / 50명; viral content = 140건 (Jungsaemmool); Jungsaemmool IMC campaign is described as "기획 참여·운영 서포트", not sole ownership; 979% is shown as ROAS. Also (2026-10-06): JSM viral 2.3만 is an *average* view count; PORTRÉ 06 '1위' is Olive Young makeup category; PORTRÉ 02 carries the SNS growth numbers (followers 1.7만 → 3.7만, avg reach 70만+); PORTRÉ 07 is '팝업 & 단독 매장' = DDP Kurly Beauty Festa booth (25.10.30–11.02) + Seongsu flagship The Atelier opened 26.05 with a media day; About ROLE is 'Brand & IMC Marketing'.
- Project detail pages use the case-study layout (split hero, facts row, metrics, GOAL/ACTION, captions) driven by optional `period`/`metrics`/`story`/`captions` fields on each `portreRaw`/`jungsaemmoolRaw` entry; the card thumbnail wrapper uses a fixed `height:'325px'` because `aspect-ratio` with a fixed px width misrendered.
- Project images (2026-10-06): every PORTRÉ/JUNGSAEMMOOL project now has exactly one image — `images: [X]` with `cardImage` the same (JSM 03's square ad grid is used as-is; the user prefers the card to fill and crop slightly rather than show white padding). X is a 1600×2000 collage in `uploads/project/` (`*-collage.jpg`) or a single picked image (PORTRÉ 04 `viral-marketing-02.jpg`, JSM 04 `ondeumidieo_3.png`). The detail page therefore shows that image in the hero and no gallery; `captions` were removed. Collages were built with Pillow (cover-crop into cells); source images the user sent in chat were saved as `campaign-03..05`, `popup-03..04`, `jsm-imc-screenshot`, `jsm-viral-01..04`, `jsm-performance-ads` (.jpg). Old per-project images are left in `uploads/`. To change one, rebuild that collage file rather than re-adding a gallery.

## Content added 2026-12-26 (both repos)

MODEL: `model-17` Foaming Hand Wash Nouveau (4) and `model-8` Shade & Shine Duo replaced with the reshoot (`shade-shine-duo-v2-01..05.jpg`; the blue-background `shade-shine-duo-01..03.jpg` are the user's "구버전" — don't bring them back). PHOTO: `photo-25` Holiday (53, `uploads/holiday-2026/`, mixes holiday sets, plain product refills and AI composites — the user asked for the whole folder) and `photo-24` Foaming Hand Wash Nouveau (53). VIDEO: 5 hand wash clips prepended. AI: `ai-holiday-2026` (3 clips). Source files come from the company shared Drive, which is only reachable through the user's logged-in Chrome (select in the folder → Download; Drive lazy-loads 50 items, so scroll to the end before Cmd+A or files get missed).

## Recurring workflow with this user

The user (woojeongkim-eng) regularly hands over a new folder/zip of raw photos or files and expects it pushed live with minimal back-and-forth. Their stated pattern: they give the folder, say which site(s) it's for ("archive만" / "portfolio만" / "둘 다"), and expect compression + non-ASCII renaming + diffing + `git commit`/`push` to happen without re-confirming each step — treat "here's a folder + site scope" as standing authorization to carry the change all the way to a live push on the site(s) named, following the conventions in this file (don't ask "should I push?" again once scope is given). Still use judgment: if something is genuinely ambiguous (e.g. which folder/category a given photo belongs to, or which specific image within a folder they mean), ask rather than guess — a wrong live thumbnail is a worse outcome than one clarifying question.

They cannot give raw code — they're not a developer. Everything (index.html edits, image compression, git operations) is this assistant's responsibility; the user only supplies files and plain-language direction (e.g. "Pure Glacé 커버를 02번 사진으로 바꿔줘").

If a chat message includes photos as inline attachments (not a folder), there is no way to save those to local disk directly — ask the user to either (a) drop the actual files into a folder ("모델컷 최종본" on their Desktop is the usual source folder for model shoot photos) so they're reachable on disk, or (b) confirm the attached photos are visual references to files *already* in that folder, in which case open and visually compare the folder's candidate files to find the exact match (slow but works — this is how the 9 cover-photo picks in history item 6 above were resolved) rather than guessing from the folder's default ordering.

## Repo size note

`.git` history is ~3.5GB (original uncompressed image blobs from early batch commits) even though the working tree is small. Expected — no need to shrink history.
