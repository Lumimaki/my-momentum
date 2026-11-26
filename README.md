# Stillpoint (my-momentum)

Stillpoint replaces Chrome’s new-tab page with a personal dashboard for choosing a daily focus, tracking small tasks, and taking a short break. It combines a local clock and personalised greeting with rotating scenic backgrounds, browser-generated focus sounds, and a guided meditation timer.

## Setup and installation

1. Clone this repository or download it as a ZIP and extract it.
2. In desktop Google Chrome, open `chrome://extensions`.
3. Turn on **Developer mode**, then click **Load unpacked**.
4. Select the project folder containing `manifest.json`, then open a new tab. If Chrome asks whether to keep the new-tab change, confirm it to keep using Stillpoint.

The extension runs directly from the HTML, CSS, JavaScript, and Manifest V3 files. It requires no package installation, API credentials, configuration file, or build step. The manifest requests the `storage` permission to save dashboard data.

To restore Chrome’s new-tab page, return to `chrome://extensions` and switch off **Stillpoint New Tab**. Use **Remove** if you also want to uninstall it and delete its saved data.

## Using the dashboard

- Enter an optional name beside the greeting. The clock uses the browser’s local time and locale.
- Save one focus for today and use **Edit** to revise it. Add tasks under **Small steps**, use the check button to toggle completion, and use **×** to delete a task.
- Choose **Soft keys**, **Gentle rain**, or **Deep brown**, then use the play button and volume slider. The sounds are generated in the browser using Web Audio.
- Choose a 5-, 10-, 15-, or 20-minute meditation. Start, pause, resume, or reset the timer. The guide cycles through a 4-second inhale, 4-second hold, and 6-second exhale. A bowl chime plays when the session finishes if audio is available.
- Click **Change view** to cycle the background manually. The background also rotates once a minute while the tab is running.

## Demonstration

![Stillpoint dashboard demonstration with an original neutral background](screenshots/demo.png)

The demonstration image uses the real Stillpoint interface with empty sample fields. Its original Unsplash photograph was replaced with an original neutral gradient for publication, so the screenshot contains no personal data or third-party photograph.

Use an unpacked installation in desktop Chrome and sample text for the walkthrough.

1. Open a Stillpoint tab, enter a sample name such as `Demo`, and show the personalised greeting and local clock.
2. Save `Review project notes` as today’s focus and use **Edit** to revise it. Add a sample task, mark it complete, then delete it.
3. Choose a focus sound, start playback, adjust the volume, then pause.
4. Start a five-minute meditation and show the breathing guide. Pause and resume it. Leave the tab open until the timer finishes if you want to demonstrate the bowl chime.
5. To demonstrate the storage fix, keep the first tab open, open a second tab, and add `Test task` under **Small steps**. Return to the first tab and click **Change view**. Open a third tab and look for `Test task`.

The three-tab sequence in step 5 was manually verified in Chrome. The task remained saved and appeared in the third tab. The other steps are a walkthrough. See the [audit record](AUDIT.md) for validation details.

## Data collection and persistence

Stillpoint saves the optional name, daily focus and its local calendar date, task text and completion status, and preferences for volume, sound mode, and background. Each task has a generated ID for editing and deletion. The dashboard has no accounts, analytics, or application server. It keeps these records in the browser profile and does not send them to Unsplash.

The extension uses `chrome.storage.local`. When the dashboard is opened as a standalone page without access to extension storage, it uses that page’s `localStorage` where available. These stores are separate, and Stillpoint does not sync data between profiles or devices.

Each setting saves independently, so changing the background in an older tab preserves tasks and other settings saved in another tab. Task actions read the latest saved list before writing, and existing saves remain readable after the update.

The focus field starts blank when the dashboard opens on a different local calendar date. A tab left open overnight may still show yesterday’s focus until it reloads. Expiry hides the old focus. It does not immediately erase it from storage. Tasks and preferences persist across days and browser restarts. Audio playback and the running meditation timer belong to the current tab and reset when it closes or reloads.

### Legacy data and clearing storage

If you upgraded from an older version, Stillpoint keeps the original dashboard snapshot so it can recover fields that have yet to be saved separately. Editing a field or deleting a task updates the current data. The older snapshot can still contain the previous name, focus, tasks, or preferences, including a task you deleted from the dashboard.

- **Chrome extension.** Close all Stillpoint tabs, open `chrome://extensions`, and select **Remove** for Stillpoint. This clears both legacy and current data in the extension’s storage. The disable switch preserves saved data. To start fresh, load the extension again.
- **Standalone page.** Close all other copies of the page. In the remaining tab, open Chrome DevTools → **Application** → **Local Storage** and select the page’s origin. Delete the exact `stillpoint.dashboard` entry and every entry starting with `stillpoint.dashboard.`, then close or reload that tab. Repeat for each origin and browser profile where you used the standalone page.

If you used both the extension and the standalone page, clear both stores. Each Chrome profile has its own extension storage.

### Background images and offline use

The initial background and each rotated image are loaded from `images.unsplash.com`. When the browser makes a request, Unsplash can receive normal connection and request information, such as the IP address and browser information. If a photo is unavailable or the browser is offline and has no cached copy, the dashboard uses its built-in dark background. The clock, local data, and generated audio do not require access to Unsplash. [Unsplash Privacy Policy](https://unsplash.com/privacy)

The source review matched all four image files to their original Unsplash pages and verified the photographer credits and standard Unsplash License listed on each page.

- **Luca Bravo**, boathouse on a mountain lake and the default background. [Original photo](https://unsplash.com/photos/brown-house-near-body-of-water-zAjdgNXsMeg) · [Image file](https://images.unsplash.com/photo-1470770841072-f978cf4d019e)
- **Jake Blucker**, road through red rock at Valley of Fire State Park. [Original photo](https://unsplash.com/photos/black-concrete-road-surrounded-by-brown-rocks-tMzCrBkM99Y) · [Image file](https://images.unsplash.com/photo-1500530855697-b586d89ba3ee)
- **Dawid Zawiła**, *Hopeful Horizons*. [Original photo](https://unsplash.com/photos/trees-under-cloudy-sky-during-sunset--G3rw6Y02D0) · [Image file](https://images.unsplash.com/photo-1470252649378-9c29740c9fa8)
- **Pietro De Grandi**, rowboats on Pragser Wildsee. [Original photo](https://unsplash.com/photos/three-brown-wooden-boat-on-blue-lake-water-taken-at-daytime-T7K4aEPoGGk) · [Image file](https://images.unsplash.com/photo-1501785888041-af3ef285b470)

The standard Unsplash License permits commercial and non-commercial use and encourages optional attribution. It restricts selling images without significant modification and compiling them to replicate a competing image service. Separate rights that may apply to recognisable people, brands, or works depicted in the photos remain unverified. [Unsplash License](https://unsplash.com/license) · [Unsplash Terms & Conditions](https://unsplash.com/terms)

## Learning challenges and approaches

- **Chrome extension structure.** The Manifest V3 new-tab override points to a local HTML page. The dashboard uses standard browser APIs for its UI and requests extension storage for persistence.
- **Audio synthesis and timer accuracy.** The player uses oscillators, generated noise, filters, and gain controls. The meditation timer calculates time remaining from a deadline so delayed callbacks do not accumulate countdown drift.
- **Shared storage across tabs.** The initial Chrome test exposed a lost update because an older tab saved its entire dashboard snapshot when the background changed. The fix uses independent storage keys and applies task operations to the latest saved list. Web Locks serialize task operations across tabs where supported. The same Chrome sequence passed after the fix.

## Limitations and AI assistance

- Open tabs can display older values until reloaded. Editing a task refreshes that tab’s task list from storage. Concurrent edits to the same preference or focus use the last saved value. Where Web Locks are unavailable, overlapping task writes from different tabs can still conflict.
- The extension targets desktop Chrome. Background-tab throttling and browser audio policies can delay or prevent the completion chime. Standalone storage availability depends on the browser and how the page was opened.
- Codex assisted with the publication audits, documentation, file exclusions, storage fix, and simulated checks. The original failure and subsequent pass were reported from manual testing in Chrome.

Chrome’s documentation covers local installation and when extension storage is cleared. [Load an unpacked extension](https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world#load-unpacked) · [Extension storage](https://developer.chrome.com/docs/extensions/reference/api/storage)
