# Stillpoint publication audit record

This record accompanies the second publication audit of Stillpoint, the Chrome extension in the `my-momentum` Git repository.

## Preliminary audit and repository verification

The preliminary review was affected by confusion over the workspace and the scope of the project. The initial publication audit established scope by checking the Git root, status, tracked files, and local history from within `my-momentum`. Its findings apply to Stillpoint. The parent AI NOVA workspace was outside scope.

At the initial audit, `main` matched the local `origin/main` tracking ref and the working tree was clean. Git tracked five files. The audit inspected the working tree and searched file contents in the locally reachable history and reflogs for common credential and personal-data patterns. The remote repository and its server-side history were outside that inspection.

## Confirmed findings and improvements

| Initial finding | Follow-up |
| --- | --- |
| The README described the project and meditation timer, with gaps in setup, interaction, data handling, learning, limitations, and AI assistance. | The [README](README.md) now covers project purpose, data collection, persistence, interaction, setup and installation, learning challenges and approaches, and limitations and AI assistance. It also includes a demonstration and data-clearing steps. |
| The initial and rotating backgrounds use Unsplash and can generate third-party requests. | The README documents request privacy and offline behaviour. All four original photo pages were matched by their Unsplash image paths. The pages identify the photographers and list the standard Unsplash License. The application still uses the same four backgrounds. |
| The repository lacked a `.gitignore`. No local config, caches, dependency directories, or generated files were tracked. | Added [`.gitignore`](.gitignore) rules for macOS metadata, local editor files, environment files, signing keys, and packaged extensions. Git ignore checks confirmed matches for representative filenames. |
| The source scan found no hard-coded credentials or saved user records. Git commit metadata contained an author email address that would be visible if the existing history were published. | The effective Git author and committer settings were verified as using GitHub noreply format for future commits. Existing history was preserved. |
| The extension uses standard browser APIs and no package dependencies, build step, API credentials, or configuration example. | Documented these setup facts. Reviewed [`manifest.json`](manifest.json) and confirmed its sole permission, `storage`, supports persistence. |
| The repository had no source-code license. | The license decision remains open pending approval. The Unsplash terms apply to the photos. |

## Reproduced multi-tab storage bug

The manual Chrome test started with two Stillpoint tabs. The tester added `Test task` in the second tab, returned to the first tab, and clicked **Change view**. The task was missing when a third tab opened.

The first tab still held a snapshot from before the task was added. A background change saved that entire snapshot, overwriting the task list in shared browser storage. The fix in [`newtab.js`](newtab.js) persists name, focus and date, tasks, volume, sound mode, and background independently. A task action reads the newest list and applies the add, completion, or deletion operation. Web Locks serialize those edits across tabs where available. Reads fall back to the legacy snapshot for fields with no separate value, and opening a tab leaves storage alone.

## Regression evidence

| Check | Result and scope |
| --- | --- |
| Simulated three-tab regression | Passed with mocked Chrome extension storage and mocked standalone `localStorage`. The test ran the dashboard JavaScript in separate simulated tabs sharing each storage backend. |
| Additional simulated storage checks | Passed for legacy reads, manual and automatic background rotation, independent preference writes, overlapping task edits with mocked Web Locks, deleting the last task, hiding an expired focus, and recovering from a failed task save. The no-lock checks covered sequencing within a single tab. |
| Manual Chrome three-tab regression | The reported manual retest passed after the fix. The task added in tab 2 remained saved and appeared in tab 3 after **Change view** was clicked in tab 1. |
| Static and Git checks | Manifest parsing, permission review, local asset references, representative ignore rules, effective noreply identities, and the whitespace check passed during implementation. |

## Second publication audit

The second audit inspected the current project files, Git status, the index, and local Git objects. At the time, `main` matched the local `origin/main` tracking ref. `README.md` and `newtab.js` had unstaged changes, and `.gitignore` and `AUDIT.md` were untracked. Publishing the existing branch tip would omit those updates. The four files need to be reviewed together before the publication commit.

| Check | Finding |
| --- | --- |
| Sensitive data | The scan found no hard-coded credentials, signing keys, or saved user records in the seven project files or inspected local Git blobs. Existing `main` commits contain author email metadata outside GitHub’s noreply format. The effective author and committer identities use GitHub noreply for future commits. |
| File exclusions | Representative macOS, editor, environment, signing-key, and packaged-extension paths matched `.gitignore`. The checkout contained no local configuration, caches, dependency folders, or generated files to exclude. |
| Setup and README | All seven submission requirements were covered. The manifest parsed, local asset references resolved, and the sole permission, `storage`, matched the implementation. There were no missing dependency or configuration files. |
| Backgrounds | All four README image paths matched the source. The original page, photographer, and published Unsplash License for each image had already been verified during preparation. |
| Test evidence | The manual three-tab Chrome pass was confirmed by the tester. The second audit reviewed that report and ran static checks. |
| Legacy storage | Editing a field or deleting a task can leave the old value in the retained snapshot. The README now explains the limitation and how to clear both the legacy snapshot and the current keys. [Data-clearing instructions](README.md#legacy-data-and-clearing-storage) |

## Remaining limitations and unverified concerns

- Open tabs can display old values until reloaded. A task edit refreshes the task list in that tab. Concurrent changes to the same setting use the last saved value. Where Web Locks are unavailable, overlapping task writes from separate tabs may still conflict.
- Focus resets on opening the dashboard on a new local date. Existing tabs may show an earlier focus until reloaded, and expiry alone leaves the old value in storage. Audio and active timers are scoped to their tab. Browser audio policies and background throttling can affect the chime.
- The confirmed Chrome result covers the three-tab storage sequence. There are no separate manual results recorded for unpacked installation and disablement, clearing data, offline image fallback, other browser compatibility, timer timing, or audio and the bowl chime.
- The original pages and their published photo license terms were confirmed. Any separate rights in depicted subjects were outside the review, and photo availability still depends on Unsplash and browser caching. See the [photo sources and terms in the README](README.md#background-images-and-offline-use).
- Publishing the preserved history makes the existing commit metadata visible. Approval to disclose it, GitHub repository visibility, and the contents of server-side history remain unverified. Publish only the intended branch so local agent and Codex refs stay private. The source scan cannot rule out all sensitive data.
- A source-code license remains a separate decision pending approval.

## Demonstration image review

The publication screenshot contains the real Stillpoint interface with the optional name, focus, and task fields left empty. The scenic Unsplash photograph visible in the original capture was replaced with an original neutral gradient before inclusion. This avoids publishing personal data or relying on third-party photograph rights for the demonstration image. The application itself continues to use the four documented Unsplash backgrounds.
