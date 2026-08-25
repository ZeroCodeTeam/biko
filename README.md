# Biko

Landing page for **Biko**, a bicycle ride tracker for Android and iOS that
counts the CO₂ your rides avoid. The page leads on that: the carbon saving is
the headline, the tracking is how it is measured, and privacy is a supporting
feature rather than the pitch. Built with Jekyll, hosted on GitHub Pages. Structure and theme are shared
with the `just_expenses` site.

### Prerequisites

- Ruby (version 2.5 or higher)
- Bundler (`gem install bundler`)

### Running the Development Server

1. **Install dependencies** (first time only):
   ```bash
   bundle install
   ```

2. **Start the local server**:
   ```bash
   bundle exec jekyll serve
   ```

3. **View the site**:
   Open your browser and navigate to:
   ```
   http://localhost:4000
   ```

The site will automatically reload when you make changes to your files.

### Editing the site

- **`_config.yml`** — app name, tagline, description, store links, feature list
  and every colour on the page. Most edits happen here and nowhere else.
- **`_pages/`** — Privacy Policy, Terms & Conditions and FAQ. Each is a Markdown
  file with `layout: page`; they are linked automatically in the footer.
- **`assets/appicon.png`** — the app icon (copied from the app's
  `assets/icon/play_store_512.png`; regenerate from there if the icon changes).
- **`assets/download-qr.svg`** — the desktop "Scan to download" QR code. It
  encodes `https://zerocodeteam.github.io/biko/download.html`; regenerate it if
  that URL changes (`pip install segno`, then
  `segno.make(url, error='m').save('assets/download-qr.svg', kind='svg', scale=10, border=0, dark='#0e2a6b', light=None)`).
  On desktop the theme hides the store badges and shows this card instead, so a
  missing QR file leaves the hero with no download option at all.
- **`assets/screenshot/`** — the phone mockup's screen. Holds `light-home.png`
  and `dark-home.png` (the app's home screen in each theme); the page picks
  between them from the visitor's `prefers-color-scheme` and switches live if it
  changes. A file named `light-*` is used in light mode, `dark-*` in dark mode,
  any other name for both. Portrait, roughly 19.5:9 — the current pair is
  1179x2556.
- **`assets/videos/`** — optional; a `.mp4` / `.webm` / `.ogg` here replaces the
  screenshot with an autoplaying clip in the device frame.

### Before publishing

- Set `appstore_link` (and `ios_app_id`, plus `enable_smart_app_banner: true`) in
  `_config.yml` once the iOS app is live, and update the iOS branch of
  `download.html`. Until then the App Store badge is hidden and the Android
  Play Store badge is the only download button.
- `baseurl` in `_config.yml` is set to `/biko`, which is right for
  `https://zerocodeteam.github.io/biko`. If the site moves to a custom domain,
  add a `CNAME` file and set `baseurl: ""`.
