<div align="center">

# ✨ My Frame — by DeTLeng

### Your Photos. Your Memories. Your Privacy.

**A private, browser-based digital photo frame.**  
Turn a collection of personal photos into a beautiful animated photo wall — without a photo upload, account, installation or paid API.

**V5 · Final Edition** &nbsp;·&nbsp; **HTML · CSS · JavaScript** &nbsp;·&nbsp; **Local-first**

[**Open My Frame**](https://myframe.detleng.com/) · [**Explore the interactive project story**](https://myframe.detleng.com/readme.html) · [**DeTLeng Portfolio**](https://portfolio.detleng.com/)

**Created by Muhammad Naveed Ishaque**  
Human direction · AI-assisted implementation · Real-device feedback

</div>

---

## 🌿 The idea

My Frame began during a relaxed conversation about finding a simple, enjoyable way to display family photographs. Rather than uploading personal images to a website, why not let the browser show them directly from the user's own device?

Muhammad Naveed Ishaque brought the original idea, established the requirements, guided the design, tested the evolving experience and identified improvements. Through an ongoing dialogue with AI, those observations became concrete implementation steps. The project moved from an idea to a usable digital product in five successive versions.

> **Start with an idea. Discuss it. Build it. Test it. Improve it. Enjoy the journey.**

This is the DeTLeng approach to human–AI collaboration: the human directs the solution; AI helps implement and refine it. Curiosity, practical testing and enjoyment drive the work.

## 💡 What My Frame does

| Feature | Experience |
| --- | --- |
| 📁 Local photo selection | Select multiple images, choose a folder where supported, or drag and drop files and folders. |
| 🖼 Photo wall | Centre-focus, single-image and mosaic layouts with previous/next navigation and fullscreen. |
| 🎨 Embedded demo | Choose 12 original SVG illustrations, 46 Langdock research SVG slides, or all 58. Photo-demo guidance stays off the research artwork. |
| 📐 Fit to Screen | Show complete portrait or landscape photos without cropping; optional Fill Frame mode. |
| ⏱ Smart timer | 3, 6 or 9 seconds, or custom whole-second durations from 1 to 3,600. Default: 3 seconds for photos; 9 seconds for research and combined demos until a duration is chosen. |
| 🔊 Speaking Memories | Ten fixed English messages rotate beneath the photos; research slides narrate their own public headings. Browser speech attempts to start automatically; a speaker control enables, mutes or retries speech. |
| 🗣 Voice speed | Auto, Slow, Normal and Fast; auto adjusts the estimated speaking rate using slide duration. |
| ☀ Screen protection | Requests a native Screen Wake Lock while a visible slideshow plays; monitors the lock, tries to recover it and uses an embedded silent-video compatibility fallback where appropriate. |
| 🔀 Playback controls | Play/pause, shuffle, manual navigation, fullscreen and keyboard shortcuts. |
| 🔒 Privacy | Selected photos are displayed locally by the browser. My Frame has no photo-upload endpoint or database. |

## 🚀 Try it

1. Open [myframe.detleng.com](https://myframe.detleng.com/).
2. Choose **Demo album** (Original illustrations / Langdock research / All illustrations), click **Try demo** to replay it, or select your own photos or a folder.
3. Choose the layout, picture fit and slide duration.
4. Switch the English voice on or off using the speaker control.
5. Enjoy fullscreen mode. Pause or clear the photos whenever you wish.

> [!NOTE]
> In the original photo demo, the overlays explain how to select photos. They disappear automatically when personal photos or research slides are displayed. Small phone thumbnails use a compact Demo Preview label.

## 🛠 How this website was built

<details open>
<summary><strong>V1 — From conversation to functional prototype</strong></summary>

- Defined a local-first digital photo frame, not a cloud photo gallery.
- Built the centre-focused photo wall and original SVG demo illustrations.
- Added photo/folder selection, drag-and-drop, slideshow controls and browser-only image handling.
- Used HTML, CSS and JavaScript in one self-contained application.

</details>

<details>
<summary><strong>V2 — Fit to Screen and the mobile experience</strong></summary>

- Real-device feedback highlighted portrait/landscape fit and mobile display timeout.
- Made the complete image visible using CSS object-fit and responsive layouts.
- Added the Screen Wake Lock API to request an awake screen during playback.
- Preserved the original gallery and privacy model.

</details>

<details>
<summary><strong>V3 — Speaking Memories and programmable timing</strong></summary>

- Changed the default slideshow to three seconds and added 3/6/9/custom timing.
- Introduced ten short English messages with browser-native speech synthesis.
- Synced messages to loaded slides, added automatic/manual speaking speeds and a mute/retry control.
- Kept voice narration independent of personal photo contents and filenames.

</details>

<details>
<summary><strong>V4 — A stronger screen-protection strategy</strong></summary>

- A subsequent device test revealed the screen could still sleep.
- Removed the manual Wake Lock checkbox; playback now requests screen protection automatically.
- Added lock-release recovery, an independent watchdog and foreground/interaction recovery.
- Added a tiny embedded silent-video fallback for compatible browsers if the native lock cannot be held.
- Stops screen protection when the slideshow pauses, clears or becomes inactive.

</details>

<details>
<summary><strong>V5 — Clear demo guidance and final polish</strong></summary>

- Added a Demo Preview overlay across the illustration gallery.
- Clarified that users select or drop photos, rather than upload them.
- Removes demo labels when personal photos load and restores them on Try Demo.
- Preserved the features validated in earlier iterations.
- Prepared the deployment domain, this README and the interactive project story.

</details>

<details>
<summary><strong>V5.1 — Research Demo Edition</strong></summary>

- Preserves all 12 original illustrations and ten Speaking Memories phrases.
- Integrates all 46 original SVGs from [DeTLeng Research V2.5.3](https://research.detleng.com/) in their original order, with no external image requests.
- Adds three selectable albums: 12 original illustrations, 46 research slides, or all 58.
- Speaks the public research heading for each research slide; personal filenames remain private.
- Uses 9 seconds as the research/combined default, while respecting manually chosen durations.

</details>

### Human + AI workflow

```mermaid
flowchart LR
 A[Idea and conversation] --> B[Requirements and design]
 B --> C[Prototype]
 C --> D[Device testing]
 D --> E[Feedback and improvements]
 E --> F{Ready?}
 F -- Iterate --> B
 F -- Release --> G[My Frame V5]
```

The important part of the process was the feedback loop: Muhammad Naveed Ishaque tried the application, explained what felt right and what needed work, and the next version addressed those observations. Functional logic checks supplemented that device feedback.

## 🔧 Technical architecture

```text
User selects files / folder
            │
            ▼
Browser File API → temporary local object URLs
            │
            ▼
Responsive CSS gallery → slideshow controller
            │
            ├─ Built-in text → Web Speech API
            └─ Active slideshow → Screen Wake Lock API
                           ↳ Silent embedded media fallback
```

| Technology | Purpose |
| --- | --- |
| HTML5 + CSS | Responsive interface, layouts and embedded SVG artwork |
| Vanilla JavaScript | Slideshow state, timer, file handling, controls and message rotation |
| File API + Blob URLs | Read selected images locally; release temporary URLs when no longer needed |
| Web Speech API | Read only the ten built-in English messages or public research slide headings |
| Screen Wake Lock API | Request screen-awake protection while playback is visible and active |
| Embedded media | Silent best-effort backup for compatible browsers |
| GitHub Pages | Serve the static files at the configured custom domain |

### What it does not need

- A photo-processing backend or cloud photo-storage service
- A database, account, password or paid AI API
- An installation or external JavaScript framework
- Permission to access a folder until the user voluntarily selects it

## 🔐 Privacy and compatibility

**Your photos remain on your device.** The application uses local files and temporary object URLs. Its own content security policy blocks network connections and permits local image/media data. External portfolio links open their own websites if selected.

The voice feature reads fixed public phrases and research slide headings — it does not inspect photos or send personal photo names to a speech engine. It prefers a device-local English voice, but a browser may use its own remote speech service for the fixed text.

<details>
<summary><strong>Why might automatic voice not start?</strong></summary>

Some mobile browsers block speech until a user gesture. Tap the speaker control to retry. Available voices, timing and pronunciation depend on the browser and operating system.

</details>

<details>
<summary><strong>Why might a device still switch its screen off?</strong></summary>

Screen Wake Lock is a request to the browser and operating system, not an override of system policy. HTTPS is recommended. Power-saving settings, low battery, background tabs or browser limitations can prevent it. The application tries to recover a released lock and offers a silent compatibility fallback; neither guarantees that every device will remain awake.

</details>

<details>
<summary><strong>Are personal photos uploaded or permanently saved?</strong></summary>

No photo upload or persistent photo storage is implemented in My Frame. Clear, refresh or close the page to discard the current in-memory selection. Browser file-selection permission is managed by the device.

</details>

## 📦 Run or deploy

No build step is required. Open `index.html` in a browser for a local preview. For the hosted version, GitHub Pages serves the root of the `main` branch with the existing custom-domain CNAME.

| File | Purpose |
| --- | --- |
| `index.html` | Complete single-file photo frame application |
| `readme.html` | Interactive browser-based project story and documentation |
| `README.md` | GitHub repository documentation |
| `CNAME` | Existing GitHub Pages custom domain — `myframe.detleng.com` |

For best compatibility with the native screen-awake API, use the HTTPS-hosted application.

---

## 👤 About the creator

**Muhammad Naveed Ishaque** · DeTLeng

A practical human–AI collaboration project, demonstrating how a small everyday idea can become a useful digital experience through discussion, implementation, testing and iteration.

[Portfolio](https://portfolio.detleng.com/) · [DeTLeng Network](https://network.detleng.com/) · [GitHub](https://github.com/Navid-Ishaq/myframe-detleng)

<div align="center">

**Learn. Build. Test. Improve. Enjoy.**

*Your Photos. Your Memories. Your Privacy.*

</div>
