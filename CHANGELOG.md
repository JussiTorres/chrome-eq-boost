# Changelog

All notable changes to the "Heliosphere - EQ & Volume Boost" extension will be documented in this file.

## [2.2.0] - 2026-12-05

### 🎨 Rebrand & Visual Identity
- **Official Rebrand to Heliosphere:** Rebranded the extension across the manifest, UI surfaces, and all 28 supported locales to **Heliosphere - EQ & Volume Boost**.
- **Redesigned Icon Suite:** Shipped a brand-new set of crisp, high-contrast extension icons (`icon16.png`, `icon48.png`, `icon128.png`) and a sharper `logo-horizontal.png` featuring refined ring geometry and atmospheric depth.
- **Theme-Adaptive Vector Header:** Replaced the single static header image with `logo-horizontal.png` for Light and Dark modes, paired with a 1:1 scale-matched inline `<svg>` in Custom Theme mode that dynamically adapts to the active `--primary` accent color.

### 💄 UI Polish & Initialization Fixes
- **Zero-Flicker Startup Paint:** Eliminated a DOM paint race condition where `"Extension enabled"` briefly flashed on popup open. Removed hardcoded HTML fallback text and `data-i18n` overwrites on `.toggle-label`, hydrating the toggle state, label, and reset button synchronously at `0ms` from `localStorage`.
- **Unified Power-State Transitions:** Hooked the `.header-viewport` logo container into the centralized disabled state (`0.91` opacity with `0.3s` ease transitions) and tuned section title/value opacities so both the PNG and custom SVG fade in lockstep with the rest of the controls.

## [2.1.2] - 2026-10-23

### 🐛 UX & Logic Hardening
- **Conflict Resolution Engine:** Replaced the silent `tabCapture` rejection with a dedicated error state. If another app or extension is blocking audio, the UI temporarily locks, flashes red, and explains the blockage before gracefully resetting.
- **Centralized UI Lock:** Moved slider and reset button enablement logic inside a strict centralized state manager (`uiStatus.js`). Controls now require full audio engine connection before unlocking, eliminating "ghost clicks" during the "Initializing..." phase.
- **Race Condition Eradicated:** Stopped stripping the marquee animation class before background worker shutdown, allowing the DOM to clean up in a single synchronous frame and preventing overlapping text artifacts when toggling off.
- **Takeover Flash Fix:** Removed legacy manual UI overrides during tab takeover, allowing the centralized lock to handle state transitions without causing the reset button to visually flash.

### 💄 CSS & Localization Polish
- **Anti-Squish Flexbox:** Applied strict `flex-shrink: 0` constraints to the main toggle switch and settings icons, ensuring they maintain their exact dimensions even when displaying extremely long translated strings (like German).
- **Decoupled Disabled State:** Shifted the CSS fade-out trigger from the physical checkbox to a logical label class (`.label-disabled`). This prevents the UI from lighting up or "color popping" while the switch physically animates a rejection.
- **Native Error Translations:** Injected character-width optimized translations for the new "Audio blocked by another app" error across all 28 supported locales, ensuring perfect pixel alignment for Latin, Cyrillic, and CJK text.

## [2.1.1] - 2026-10-21

### 🐛 Bug Fixes & Audio Tuning
- **"Anti-Booster" Volume Drop Fix:** Raised the master compressor threshold from `-24.0dB` to `-16.0dB`. This prevents the audio graph from aggressively squashing standard-volume streams when the extension is first enabled, directly resolving reports of the volume dropping instead of boosting.
- **EQ Distortion Prevention:** Calibrated the compressor with a `5.0` ratio and an ultra-soft `24.0` knee. This safely glues the frequencies together and prevents harsh digital clipping when applying heavy +15dB bass boosts.
- **Restored Transient Punch:** Reverted the compressor attack and release times back to their v2.0.0 magic numbers (`0.003s` attack, `0.25s` release). This ensures the initial "thump" of heavy bass notes retains its physical punch and deep sustain without causing the vocals to aggressively pump or duck.

**[2.1.0] - 2026-10-18**

**🎧 Audio Engine & DSP Overhaul**

* **Analog-Style Parameter Smoothing:** Replaced instantaneous slider assignments with 15ms exponential time-constant smoothing (`setTargetAtTime`). Adjusting sliders or switching presets now glides seamlessly, completely eliminating digital "zipper noise," clicks, and pops.
* **Expanded & Re-Tuned Library:** Added 4 new built-in genre profiles: *Reggaeton*, *House / Afro House*, *Post-Punk*, and *Phonk*. Completely re-tuned all existing presets (Pop, Rock, Deep Bass, Hi-Fi Master, etc.) for superior dynamic range, punch, and spatial clarity.
* **Strict Q-Factor Adherence:** Removed the global `0.0001` Q-factor override on shelving filters, applying the `0.7` musical bandwidth exclusively to the peaking filter (mids). This aligns perfectly with Web Audio API specifications for much cleaner frequency slopes.

**🚀 Performance & UX**

* **Strict Preset Ordering:** Rewrote the preset initialization engine to enforce a strict visual hierarchy. Built-in default profiles are now permanently locked to the top of the dropdown menu, with custom user presets appended below.
* **Anti-Flicker Marquee Engine:** Implemented an in-place "Soft Update" algorithm for the scrolling status text. Track titles and favicons now update without rebuilding the DOM, eliminating visual stutter during track transitions.
* **SPA Continuous Playback:** Removed the `chrome.tabs.onUpdated` listener. URL changes on Single Page Applications (like YouTube and Spotify) no longer prematurely tear down the audio context, relying exclusively on the native `MediaStream.onended` event.

**🛠️ Stability & Security**

* **Silence Watchdog Fix:** Re-routed the `AnalyserNode` to tap the audio stream directly from the pre-EQ `sourceNode`. Low volume levels or negative EQ profiles (like "Late Night") no longer trick the silence detector into falsely shutting down the extension.
* **Concurrency Crash Prevention:** Implemented strict Mutex locks (`creatingOffscreenPromise`, `teardownPromise`, `isCapturingBusy`) in the service worker and an `isToggleTransitioning` lock in the UI to prevent crashes caused by rapid toggle spamming.
* **Theme Editor Security:** Added validation to block prototype pollution (e.g., `__proto__`, `constructor`) when users create custom theme names.

## [2.0.0] - 2026-07-31

### ✨ Major Features
* **EQ Preset Management System:** Integrated `presetManager.js` with localized dynamic key resolution (`getPresetName`), allowing users to toggle, customize, and save EQ curves seamlessly.
* **Expanded Global Footprint (28 Locales):** Scaled native localization from 22 to **28 languages**, introducing Finnish (`fi`), Swedish (`sv`), and full native Right-To-Left (RTL) support for Arabic (`ar`), Farsi (`fa`), Hebrew (`he`), and Urdu (`ur`).
* **Fused RTL Engine & Layout Mirroring:** Integrated dynamic document-level direction injection (`dir="rtl"`) in `i18n.js`. Prevents visual clipping and automatically handles layout mirroring across all 4 RTL languages.

### 💄 UI & Visual Polish
* **Chameleon Reset Button:** Upgraded the dynamic contrast engine for the "Reset EQ & Vol" button, implementing a new mathematical equation to perfectly adapt to active accent colors while maintaining maximum high-contrast legibility.

### 🏗️ Architectural Overhaul & Refactoring
* **Decoupled Modal Engine:** Extracted the modal confirmation engine out of `themeEditor.js` into a shared, reusable UI module serving both theme deletion/overwriting and EQ preset management.
* **Stale UI Teardown:** Added an aggressive `unload` listener in `popup.js` to automatically clear transient UI states (such as active dropdowns and open preset decks) on close.
* **Version Alignment:** Bumped all manifest tags and UI components to version `2.0.0`.

## [1.10.0] - 2026-06-06

### 🏗️ Architectural Overhaul (Core Engine)
- **Linear Audio Pipeline:** Rerouted the `AnalyserNode` and `destination` to follow the `DynamicsCompressor` node. This ensures that the visualizer and silence watchdog analyze the final, high-fidelity processed signal instead of the raw input.
- **Centralized Teardown Pipeline:** Implemented `executeCleanTeardown()` and `stopHardwareTracks()` as a strict source of truth for resource disposal, eliminating "zombie" offscreen documents and hanging casting icons.
- **Robust Auto-Healing:** Added `onstatechange` listeners to proactively resume `AudioContext` if suspended by Chromium (e.g., system sleep or tab discarding).
- **Concurrency Control:** Introduced a mutex lock (`creatingOffscreenPromise`) to prevent race conditions caused by rapid UI toggling.
- **Middleware Routing:** Implemented real-time routing for slider events, ensuring UI states persist correctly even if the service worker wakes from an inactive state.

### ✨ Features & Branding
- **New Theme - "Amber Wave":** Introduced a premium theme using a deep coffee base (`#120b08`) and vibrant amber accents (`#f59e0b`).
- **Brand Update:** Refreshed the extension's identity with the new motto: *"One world in perfect harmony."*, updated globally across all 22 locales and UI surfaces.
- **Compliance Refresh:** Updated all copyright notices to `2025-2026` across the entire codebase and `LICENSE` file.

### 🛡️ Stability & Maintenance
- **Resilience:** Implemented a new "grace period" for the silence watchdog, now featuring a 30-minute buffer for extended sessions.
- **Async Hygiene:** Standardized `onMessage` listeners to return `true` for asynchronous operations, preventing hanging message channels and potential `lastError` warnings.
- **Version Bump:** Official release v1.10.0.

## [1.9.1] - 2026-02-24

### 🛡️ Stability & Core Architecture
- **Zombie Context Fix:** Centralized audio lifecycle management to the Service Worker, preventing the `AudioContext` from running infinitely in the background when streams are cut externally.
- **Storage Crash Resolution:** Prevented random extension resets by removing direct `chrome.storage` modifications from the offscreen document. The 30-second silence watchdog now delegates shutdown commands securely to the background worker.

## [1.9.0] - 2026-02-21

### 💄 UI Overhaul ("Void" Edition)

- **The Void Dark Mode:** Established a premium, high-contrast midnight aesthetic using a deep blue-black base (#020617) and midnight slate cards (#0F172A).
- **Unified "Light-Up" Logic:** Engineered a global state-management system via CSS :has() that applies a subtle opacity "fade" when disabled and a high-luminance "glow" when active.
- **Dynamic Accent Integration:** Refactored the "Reset EQ & Vol" button to be a true chameleon; it now automatically adopts the active accent color in Custom Themes while maintaining high-contrast text.
- **High-Luminance Status Indicators:** - Swapped standard colors for **Neon Jade** (#2DD4BF) during initialization for a digital terminal feel.
  - Implemented **Electric Orange** (#FF7A00) for waiting/active states to provide maximum contrast against dark backgrounds.

### 🎨 Design & Branding Polish

- **Minimalist Footer:** Stripped the "Buy Me A Coffee" section of its container box and borders, leaving a clean, floating icon and text for a more integrated look.
- **Hierarchy Refinement:** Synchronized all header and label blues to a unified Neon Cobalt system, eliminating clashing shades in Dark Mode.
- **Value Display Clarity:** Forced slider numerical values to a high-contrast white and **Electric Orange** system to ensure readability regardless of the slider's position.

### 🌐 Global Infrastructure
- **Locale Synchronization:** Updated all 22 localized messages.json files to align with the revised UI hierarchy.

## [1.8.0] - 2026-02-17

### ✨ Audio Engineering (HD Upgrade)

* **High-Fidelity Tuning:** Refactored the audio engine to prioritize musical transparency over aggressive limiting.
* **New Dynamics Chain:** Implemented a gentle 3:1 compressor ratio with a -24dB threshold and soft-knee transition to prevent clipping while preserving dynamic range.
* **Audiophile EQ Frequencies:** - Re-tuned Bass to **80Hz** for deeper sub-frequency response.
* Re-tuned Mids to **2500Hz** to enhance vocal clarity and presence.
* Applied a musical **0.7 Q-factor** to the peaking filter for smoother, more natural frequency curves.
* **Zen Balance UI:** Increased the EQ range to **+/- 15dB**, providing a middle ground between standard fidelity and extreme boosting.

### 🌍 Localization & Infrastructure

* **Massive Locale Refactor:** Expanded the localization system with numerous new key variables to support deeper UI translation across all 22 languages.
* **UI Alignment:** Updated labels in the popup to accurately reflect the new 80Hz/2500Hz HD frequency targets and the +/- 15dB range globally.

## [1.7.0] - 2026-02-17

### ✨ New Features

- **Custom Theme Editor:** Users can now create, save, and delete their own custom themes using a new 3-color picker interface.
- **Dynamic Contrast Engine:** The "Reset" button and other UI elements now automatically switch between Black/White text based on the brightness of the user's custom accent color.
- **Smart Safety Checks:** Added a confirmation modal to prevent accidental deletion or overwriting of existing themes.

### 💄 UI/UX Improvements
- **Responsive Modal:** The delete/overwrite confirmation modal now adapts its width to the content, removing unnecessary whitespace.

## [1.6.1] - 2026-02-16

### 🏗️ Code Architecture & Maintainability

- **Modular Refactor:** Completely dismantled the monolithic `popup.js` into a robust, ES6 module-based architecture to improve scalability and debugging.
- **Logic Decoupling:** Distributed core responsibilities into specialized modules:
  - `themeEngine.js`: Dedicated handler for Dark Mode persistence and UI transitions.
  - `i18n.js`: Centralized localization engine for seamless multi-language support.
  - `storageHelpers.js`: Unified wrapper for all `chrome.storage.local` operations.
  - `uiStatus.js`: Isolated UI state management for active, waiting, and disabled states.
  - `constants.js`: Centralized configuration for audio sliders and engine polling rates.
- **Performance Optimization:** Improved initialization speed by utilizing a directory-based module loading system, reducing redundant logic execution in the popup.

## [1.5.1] - 2026-02-10

### 🎨 Visual Engineering & Branding
- **"Engineered Soft" Theme:** Completely refactored the color palette from harsh "Electric Blues" to a softer, professional "Inter Blue" (`#3b82f6`) system to reduce eye strain.
- **Brand Alignment:** Synced the UI accent colors (Orange/Blue) to perfectly match the updated `logo-horizontal.png`.
- **Donate Button Polish:** Changed the "Buy me a coffee" button from neon yellow to a matte "Latte Gold" (`#fbbf24`) with dark coffee text for a premium look.

### 🐛 Critical Fixes
- **Contrast Inversion Fix:** Fixed a critical CSS bug where text contrast variables were swapped, causing labels to be invisible in Light Mode and too dark in Dark Mode.
- **Dark Mode Readability:** Tuned section headers and labels to "Silver" (`#cbd5e1`) for better legibility against the new "True Black" (`#121212`) OLED background.

## [1.4.1] - 2026-01-17
### 🌍 Southeast Asia & Baltic Expansion
- **New Languages:** Added full native support for 6 new regions:
  - **Thai (th)**
  - **Vietnamese (vi)**
  - **Filipino (fil)**
  - **Khmer (km)**
  - **Lithuanian (lt)**
  - **Dutch (nl)**
- **Auto-Detection:** The extension now automatically detects and applies these languages based on the user's browser settings.

### 💅 UI & Polish
- **Status Text Cleanup:** Simplified the "Waiting for audio..." message across all 22 supported languages (removed the redundant "Capture started" prefix) for a cleaner, more professional look.
- **Menu Update:** Added the new languages to the Settings dropdown.

## [1.4.0] - 2026-01-13
### ✨ New Features (Retro & Interactive)
- **Retro Marquee Mode:** Added a scrolling "ticker" style song title display.
  - Features an **Interactive Double-Click-to-Copy** function (requires double-click to prevent accidental clipboard overrides).
  - Includes a **Smart Visual Buffer** (Hysteresis) that prevents the text from flashing "Waiting..." during short gaps between songs.
  - Added a toggle in Settings with a custom **Retro MP3 Player Icon** to enable/disable the effect.
- **Smart Fade Mask:** The scrolling text now features a dynamic fade effect on the edges that only activates when animation is running.

### ⚡ Core Engine Improvements
- **Auto-Healing Logic:** The popup now includes a startup "Grace Period," ignoring initial connection failures for 2 seconds to allow the audio engine to warm up without stuttering the UI.
- **Extended Battery Life:** Moved the silence detection logic to the background (`offscreen.js`). The extension now waits for **30 seconds of silence** (up from 5s) before auto-shutting down.
- **Zero-Latency Response:**
  - Removed audio analyzer smoothing for instant visual reaction to play/pause.
  - Increased UI polling rate to 500ms for a snappy 60fps feel.

### 🌐 Localization
- **Universal Support:** Added `settings_marquee` key to all 16 supported languages.
- **Refinements:** Improved grammar and native phrasing for Portuguese (BR), Ukrainian, Russian, and Turkish.

### 🛡️ Stability & Fixes
- **Windows Stutter Fix:** Forced GPU acceleration (`backface-visibility`) to eliminate marquee frame drops on Windows 11.
- **Animation Loop Logic:** Fixed a critical bug where the status update loop was forcibly resetting the animation every 500ms.
- **Race Condition Proof:** Implemented a "Kill Switch" to ignore "Zombie" messages from a closing engine.
- **Message Hygiene:** Removed redundant `syncAudioEngine` calls to prevent port flooding.
- **Error Handling:** Added safety catches to eliminate "Unchecked runtime.lastError" console noise.

## [1.3.1] - 2026-01-06
### Added
- **Auto-Language Detection:** Implemented `chrome.i18n` logic to automatically match the extension language to the browser's UI on the first run.
- **First-Run Intelligence:** Established a strict Light Mode default for new installs, ensuring the theme engine only activates persistence after the user's first manual choice.
- **UI Update:** Added a localized moon icon to the Dark Mode settings toggle for better visual clarity.

### Changed
- **Logic Centralization:** Fully refactored `popup.js` to use a single-fetch storage block, improving performance and eliminating redundant database calls.

## [1.3.0] - 2026-01-05
### Added
- Persistent Dark Mode theme engine.
- High-integrity blue theme for section titles and toggles.

### Changed
- Refactored entire CSS architecture to use dynamic variables.

## [1.2.7] - 2025-12-31
### Added
- **Greater Chinese Expansion:** Added native support for Traditional Chinese (zh_TW) optimized for Taiwan and Hong Kong users.
- **Terminology Polish:** Implemented region-specific technical terms.

## [1.2.6] - 2025-12-18
### Added
- **Global Expansion:** Expanded localization support to 15 major languages by adding native support for Portuguese-BR, Polish, Russian, Ukrainian, Turkish, Indonesian, and Korean.
- **Cultural Nuance:** Refined all "Buy me a coffee" donation labels with region-specific "treat me" phrasing for a warmer user experience.

### Changed
- **UI Refinement:** Standardized capitalization (Sentence case) across all supported locales for a unified professional look.
- **Layout Optimization:** Fixed the "floating" footer bug in Settings and About panels using flex-grow; the footer now correctly pins to the bottom of the window.
- **Code Hygiene:** Replaced heavy inline styles in the About section with dedicated CSS classes for better maintainability.

## [1.2.5] - 2025-12-17
### Changed
- **UI Refinement:** Consolidated the Status message and Conflict Warning into a single, smart status container for a cleaner interface.
- **Visuals:** Optimized spacing and typography in the popup (removed bold warning text, tightened margins).
- **Navigation:** Fixed a bug where opening the "About" panel inside Settings would cause layout issues; panels are now properly sibling-structured.
- **UX:** Moved "Buy me a coffee" and author credits to a dedicated "About" view to de-clutter the main Settings list.

## [1.2.4] - 2025-12-11
### Security (Crucial)
- **Privacy Hardening:** Removed `content.js` and the `<all_urls>` permission entirely. The extension no longer has the ability to run scripts on web pages, strictly adhering to the **Principle of Least Privilege**.
- **Manifest Cleanup:** Removed unused `scripting` and `tabs` permissions to ensure the extension only requests exactly what it needs (`activeTab`, `tabCapture`, `offscreen`).

### Added
- **Support:** Added a "Buy me a coffee" donation button in the Settings panel.
- **Localization:** Finalized native translations for Japanese, Chinese, and Hindi to improve cultural relevance.

### Changed
- **Codebase:** Refactored `popup.css` into logical sections for better maintainability.
- **Legal:** Added MIT License headers to all source files protecting authorship (Jussi Torres).

## [1.2.3] - 2025-12-10
### Added
- **Audio Activity Detection:** Implemented an `AnalyserNode` in the audio engine to detect real-time silence. The UI now distinguishes between "Active" (Green) and "Waiting for audio..." (Orange).
- **Auto-Shutdown:** The extension now automatically powers off and resets its state if the audio stream is terminated externally or if Chrome's battery saver kills the process.
- **Branding:** Replaced text header with the official "Chrome EQ Boost" logo, added a sticky footer in Settings, and fixed missing icons in the Extensions Management page.
- **SEO & Metadata:** Updated manifest description to "Powerful and simple volume boost..." and ensured high-resolution icons are correctly registered.

### Fixed
- **Core Stability:** Fixed the "TypeError: Cannot read properties of undefined" error in `offscreen.js` by implementing a safe storage loading mechanism with fallback values.
- **Console Hygiene:** Suppressed harmless "Could not establish connection" errors in `service_worker.js` using proper promise catching.
- **Ghost State Logic:** Implemented "Ghost Buster" checks on startup. The popup now verifies if the audio engine is truly alive before showing an "Active" state.
- **Conflict Resolution:** The main toggle switch now intelligently handles "Take Over" actions seamlessly.
- **UX/Safety:** The "Reset EQ & Vol" button is now strictly locked (disabled) when the extension is off to prevent accidental resets.
- **UI Polish:** Removed unsightly scrollbars across all languages and fixed startup flickering issues.

## [1.2.2] - 2025-11-28
### Added
- **UI:** Added a 'Settings' overlay panel with real-time language selector.
- **i18n:** Implemented full localization support for 8 languages (En, Es, De, Fr, It, Ja, Hi, Zh_CN).

### Fixed
- **Logic:** Implemented dynamic string replacement without requiring extension reload.
- **UX:** Added state re-validation when switching languages.

## [1.2.1] - 2025-11-21
### Fixed
- **Audio Sync:** Fixed critical bug where initial volume/EQ values were not applied until user interaction.
- **Security:** "Reset" button is now disabled during Tab Conflicts to prevent accidental stream overriding.
- **Garbage Collection:** Automatic state cleanup if the captured tab is closed externally.

## [1.2.0] - 2025-11-21
### Added
- **Smart Tab Ownership:** Tracks which tab is being captured to prevent conflicts.
- **Conflict Resolution UI:** "Take Over" panel for managing multiple audio sources.

## [1.1.0] - 2025-11-21
### Fixed
- **Audio Lifecycle:** Solved persistent audio delay bug; stream now terminates instantly on toggle off.