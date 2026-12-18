MINIGLASS 3.0 — SPATIAL GLASS EDITION
Built for iPad mini 3 / iOS 12 Safari

PACKAGE
- index.html: complete single-file dashboard (no frameworks or external JS/CSS)
- apple-touch-icon.png: matching Home Screen icon

WHAT'S NEW IN 3.0
- VisionOS-inspired layered glass, highlights, reflections and animated ambient light fields
- Five atmosphere themes: Aurora, Midnight, Pearl, Sunset and Moss, plus Custom Glow
- Eight accent colours
- Glass opacity, optical blur, corner radius, interface scale, ambient glow and edge-shine controls
- Four ambient wallpaper treatments: Aurora, Stars, Orbit and Soft Diffusion
- Digital and analog clocks, 12/24-hour mode, seconds and date options
- Drag-to-reorder widget layout (Edit / arrange widgets); arrow controls are also available
- Toggle widgets on/off and widen individual cards
- Desk, Focus and Night quick profiles
- Ambient clock display and in-dashboard Control Centre
- Export/import backup for settings, notes and calendar events
- Existing MiniGlass v2 settings, notes and calendar entries are migrated when available

PUBLISH WITH GITHUB PAGES
1. Extract the ZIP on your computer.
2. Create a repository on GitHub (or open the repository used for MiniGlass 2.0).
3. Upload/replace index.html and apple-touch-icon.png in the repository root.
4. Open repository Settings > Pages.
5. Select Deploy from a branch, choose main and /(root), then Save.
6. Open the published HTTPS address in Safari on the iPad mini 3.
7. Tap Share > Add to Home Screen. Remove the older MiniGlass shortcut first if its old icon remains, then add the updated website.

IPAD SETUP
- Open the published HTTPS site in Safari. HTTPS is required for browser location permission.
- Tap Studio to customize the look, clock, widgets and layout.
- Tap Control for quick theme switching, layout editing, ambient display and light intensity.
- To rearrange cards: Studio > Edit / arrange widgets. Drag the dotted handle or use the arrow buttons. Use the ↔ button to make a card full-width. Tap Finish arranging when done.
- Use Data > Export backup occasionally. Import backup restores settings, notes and events.

FEATURE LIMITATIONS
- Weather uses Open-Meteo. It needs Wi-Fi, an HTTPS website, and location permission after you tap Refresh. Location is not saved by MiniGlass.
- Notes, settings and events are kept in this Safari website's local storage on this iPad. They are not iCloud-synced. Export a backup before clearing Safari website data or reinstalling the Home Screen shortcut.
- Music Station plays a local audio file selected from Files. Safari pages cannot remotely control the iOS Music app. Select the audio file again after reloading the page.
- The timer and stopwatch update while the page is active. iOS may suspend web pages when they are backgrounded or the screen is locked; do not rely on it as a critical alarm.
- Control Centre controls MiniGlass only. A webpage cannot toggle system Wi-Fi, system brightness or other iPad settings.
- This is a Liquid Glass-inspired web design, not Apple's native visionOS/iPadOS interface.

COMPATIBILITY AND PERFORMANCE
- Written with older Safari-friendly JavaScript; no framework, external font, CDN or third-party library.
- CSS includes fixed-size fallbacks for newer sizing functions.
- The high-effects default intentionally uses animated gradients, blur and layered shadows. On the A7 iPad mini 3 this may feel less smooth or use more battery. For a lighter setup, enable Reduce visual effects, lower Optical blur to 10–16px, reduce Ambient glow, or turn off Floating atmosphere.
- Keep the device ventilated and avoid leaving the display at maximum brightness for long periods.

TESTING
- JavaScript syntax checked with Node.js.
- HTML parsed and checked for duplicate element IDs.
- Physical iPad mini 3/iOS 12 testing has not been performed; browser rendering and hardware performance may vary.
