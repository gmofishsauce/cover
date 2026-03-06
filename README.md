# Cover

## Requirements Document

**Project:** Cover
**Author:** gmofishsauce
**Date:** 2026-03-06

---

## 1. Overview

Cover is a two-part Mac application that hides advertising blocks on web pages by overlaying them with solid-colored borderless windows. It consists of a Chrome browser extension that detects ad elements and tracks their screen positions, and a native Swift menu bar application that displays overlay windows above the browser. Ads are technically still displayed by the browser — they are simply hidden from the user's view. Cover is intended for personal use and small-scale distribution to a handful of friends.

---

## 2. Users and Roles

| Role | Description |
|------|-------------|
| **Primary User** | A Mac user running Chrome who wants to suppress the visual distraction of advertising on web pages. Installs and configures both the native app and the browser extension. |
| **Administrator** | Same person as the primary user; no separate administrative role exists. |

There is no multi-user model, authentication, or remote access.

---

## 3. Functional Requirements

### 3.1 Ad Detection

- **FR-001:** The browser extension shall use EasyList CSS selectors to identify ad elements within the DOM of the currently displayed web page.
- **FR-002:** The browser extension shall detect ad elements that are present in the DOM at initial page load.
- **FR-003:** The browser extension shall detect ad elements that are injected into the DOM dynamically after page load (e.g., via JavaScript or lazy loading).
- **FR-004:** The browser extension shall detect video ad elements and treat them identically to display ad elements.
- **FR-005:** The browser extension is not required to detect ads served inside cross-origin iframes in version 1.

### 3.2 Position Tracking and Communication

- **FR-006:** The browser extension shall calculate the screen coordinates and dimensions of each detected ad element, accounting for the current scroll position of the page.
- **FR-007:** On initial page load, the browser extension shall report the positions of all detected ads on the page to the native app.
- **FR-008:** As the user scrolls, the browser extension shall continuously report the updated screen positions of ads that are currently visible or near the viewport to the native app.
- **FR-009:** When the user navigates to a new page, the browser extension shall notify the native app to clear all existing overlays, then report the positions of ads detected on the new page.
- **FR-010:** The browser extension shall communicate with the native Mac app using a local IPC mechanism (both components always run on the same machine).

### 3.3 Overlay Windows

- **FR-011:** The native app shall display an overlay window over each reported ad position, positioned above the browser window in the macOS window stacking order.
- **FR-012:** Overlay windows shall be borderless and shall have no title bar.
- **FR-013:** If macOS requires a title bar on overlay windows, the title bar shall display the text "Ad" and nothing else.
- **FR-014:** Overlay windows shall be fully opaque.
- **FR-015:** The default overlay color shall be black.
- **FR-016:** The user shall be able to configure the overlay color (see FR-023).
- **FR-017:** Overlay windows shall track the positions of their corresponding ad elements in real time as the user scrolls, with smooth and rapid visual updates.
- **FR-018:** As an ad element scrolls off the top or bottom edge of the browser viewport, the corresponding overlay window shall shrink in sync with the ad, disappearing completely when the ad is fully out of view.
- **FR-019:** As an ad element scrolls into the browser viewport from the top or bottom edge, the corresponding overlay window shall grow into view in sync with the ad, reaching full size when the ad is fully in view.
- **FR-020:** Fixed/sticky ad elements (those that remain at a constant position on screen regardless of scroll position) shall be tracked and covered correctly.
- **FR-021:** When the user navigates to a new page, all existing overlay windows shall be removed immediately. Overlay windows for ads on the new page shall appear as soon as ad positions are reported.
- **FR-022:** Overlay windows shall not pass click events through to the browser. All user interaction in the area of an overlay window shall be blocked.

### 3.4 Menu Bar Application

- **FR-023:** The native app shall appear only as an icon in the right-hand side of the macOS menu bar. It shall have no Dock icon and no main application window.
- **FR-024:** Clicking the menu bar icon shall display a menu containing at minimum the following items:
  - Enable / Disable toggle (enables or disables all ad covering globally)
  - Color selector (allows the user to change the overlay window color)
  - Quit (terminates the native app)
- **FR-025:** When ad covering is disabled via the Enable/Disable toggle, all overlay windows shall be hidden immediately and no new overlay windows shall be displayed until covering is re-enabled.
- **FR-026:** When ad covering is re-enabled, overlay windows shall reappear over currently visible ads without requiring a page reload.
- **FR-027:** The selected overlay color shall persist across application restarts.
- **FR-028:** The enable/disable state shall persist across application restarts.

---

## 4. Non-Functional Requirements

- **NFR-001:** The application shall run on macOS. No other operating system is required.
- **NFR-002:** The application shall support recent versions of macOS (Sonoma and later). Support for older versions is not required.
- **NFR-003:** The browser extension shall support Google Chrome. Safari support is desirable but not required for version 1.
- **NFR-004:** The overlay tracking animation shall be visually smooth and rapid, with no perceptible lag between user scrolling and overlay window movement.
- **NFR-005:** There are no constraints on CPU usage or battery impact.
- **NFR-006:** The Chrome extension shall be distributable as an unpacked/sideloaded extension (Developer Mode), without requiring Chrome Web Store publication.
- **NFR-007:** The native app shall be distributable informally to a small number of users without requiring Mac App Store publication.

---

## 5. Data Requirements

- **Overlay color:** A single color value configured by the user. Persisted locally (e.g., macOS UserDefaults).
- **Enable/disable state:** A single boolean value. Persisted locally.
- **Ad position data:** Screen coordinates and dimensions of ad elements, streamed transiently from the browser extension to the native app via IPC. Not persisted.
- **EasyList data:** A maintained list of CSS selectors used to identify ad elements. Bundled with or fetched by the browser extension; kept up to date.

There are no user accounts, no remote data storage, and no data retention requirements beyond local preferences.

---

## 6. Integration Requirements

| Integration | Nature |
|-------------|--------|
| **EasyList** | The browser extension shall use EasyList (or a compatible filter list) CSS selectors to identify ad elements. The list may be bundled with the extension or fetched from a public URL and cached locally. |
| **Chrome Extension APIs** | The browser extension shall use standard Chrome extension APIs to observe DOM mutations, calculate element positions, and communicate with the native app. |
| **macOS IPC** | The native app and browser extension shall communicate via a local IPC mechanism (e.g., Native Messaging, Unix domain socket, or similar). The specific mechanism is an implementation decision. |

---

## 7. Constraints and Assumptions

### Constraints

- **Platform:** macOS only; no Windows or Linux support required.
- **Browser:** Chrome required; Safari is a stretch goal for a future version.
- **Distribution:** Sideloaded Chrome extension (no Web Store); informal Mac app distribution (no App Store). Both components must be installable without app store accounts by the end user.
- **Same-machine only:** The browser extension and native app always run on the same machine. No network communication between components is required or supported.
- **No iframe support in v1:** Ads served inside cross-origin iframes do not need to be detected or covered in version 1.

### Assumptions

- The macOS window manager will allow a Swift application to display borderless, always-on-top windows that overlay a browser window. If this proves not to be the case, the overlay approach requires redesign.
- Chrome's Native Messaging API (or another suitable IPC mechanism) can support the message frequency required for smooth scroll tracking. If latency is too high, the IPC mechanism may need to be reconsidered.
- EasyList selectors are sufficient to identify the majority of ads encountered in practice. If ad detection coverage is poor, a supplementary detection strategy will be needed.
- Users installing the sideloaded extension are willing to enable Chrome Developer Mode and follow manual installation steps.

---

## 8. MVP Scope

The following requirements constitute the minimum viable version of Cover:

| ID | Description |
|----|-------------|
| FR-001 | Ad detection via EasyList selectors |
| FR-002 | Detection of ads present at page load |
| FR-006 | Screen coordinate calculation |
| FR-007 | Report all ad positions on page load |
| FR-008 | Continuous position updates while scrolling |
| FR-009 | Clear and refresh overlays on page navigation |
| FR-010 | Local IPC between extension and native app |
| FR-011 | Display overlay windows above browser |
| FR-012 | Borderless overlay windows |
| FR-014 | Fully opaque overlays |
| FR-015 | Default black overlay color |
| FR-017 | Real-time smooth scroll tracking |
| FR-018 | Overlays shrink as ads scroll off screen |
| FR-019 | Overlays grow as ads scroll into view |
| FR-020 | Sticky/fixed ad support |
| FR-021 | Clear overlays on page navigation |
| FR-022 | Block click events in overlay area |
| FR-023 | Menu bar icon only (no Dock, no main window) |
| FR-024 | Menu with Enable/Disable, Color, Quit |
| FR-025 | Disable hides all overlays immediately |
| FR-027 | Persist overlay color across restarts |
| FR-028 | Persist enable/disable state across restarts |

Deferred to future versions: Safari support (NFR-003), iframe ad detection (FR-005), dynamic/lazy-loaded ad detection (FR-003), video ad detection (FR-004).

---

## 9. Open Questions

- **OQ-001:** Can macOS be configured to allow a Swift app to reliably display borderless windows that stay above a Chrome browser window at all times, including when the browser is focused? This is the most significant technical feasibility question.
- **OQ-002:** Which specific IPC mechanism (Chrome Native Messaging, Unix domain socket, other) best supports the message frequency needed for smooth scroll tracking? This should be evaluated early.
- **OQ-003:** Should EasyList be bundled with the extension at build time, or fetched and cached at runtime to stay current? Bundled is simpler; fetched is more accurate over time.
- **OQ-004:** If Safari support is pursued in a future version, what is the most practical extension format — Safari Web Extension (requires Xcode + Apple Developer account) or a shared WebExtension codebase?

---

## 10. Glossary

| Term | Definition |
|------|------------|
| **Ad element** | A DOM element on a web page identified as advertising content, typically via EasyList CSS selectors. |
| **EasyList** | A community-maintained list of CSS selectors and URL patterns used to identify advertising content on web pages. Used by uBlock Origin, AdBlock Plus, and similar tools. |
| **Overlay window** | A borderless, opaque native macOS window displayed above the browser window to visually hide an ad element. |
| **IPC** | Inter-Process Communication — mechanisms for two processes on the same machine to exchange data. |
| **Native Messaging** | A Chrome API that allows a browser extension to communicate with a native application installed on the same machine. |
| **Sideloaded extension** | A browser extension loaded directly from local files via Developer Mode, without going through the Chrome Web Store. |
| **Sticky/fixed ad** | An ad element with CSS `position: fixed` or `position: sticky`, which remains at a constant screen position regardless of page scroll. |
| **Viewport** | The visible area of a web page within the browser window. |
| **UCI** | Not applicable to this project. |
