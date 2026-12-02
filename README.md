# Facebook Feed Filter

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Firefox Add-on](https://img.shields.io/badge/Firefox-Add--on-orange.svg)](https://addons.mozilla.org/firefox/addon/facebook-feed-filter/)
[![Chrome Web Store](https://img.shields.io/badge/Chrome-Web%20Store-blue.svg)][chrome-web-store]
![Version](https://img.shields.io/badge/version-1.1.0-green.svg)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/Mowd/facebook-feed-filter/graphs/commit-activity)

A lightweight Firefox and Chrome extension that removes sponsored posts, suggested content, and Reels from your Facebook feed, leaving only posts from friends and pages you follow.

## ☕ Buy Me a Coffee

If you find this project helpful, consider buying me a coffee!

<a href="https://buymeacoffee.com/mowd" target="_blank"><img src="https://mowd.tw/buymeacoffee.png" alt="Buy Me A Coffee" width="300"></a>

## 🌟 Features

- **Remove Sponsored Content**: Automatically detects and hides sponsored posts
- **Filter Suggestions**: Removes suggested posts from pages and people you don't follow
- **Hide Reels**: Filters out Reels and short video content
- **Temporary Pause**: Use the toolbar popup to pause or resume filtering at any time
- **Homepage Only**: Filtering is limited to the Facebook home feed (`/`)
- **Real-time Filtering**: Uses MutationObserver to catch dynamically loaded content
- **Performance Optimized**: Uses localized microtask scans and pre-paint CSS guards
- **Privacy Focused**: All processing happens locally, no data collection
- **Multi-language Support**: Currently supports 8 languages

## 🌍 Supported Languages

- English
- 繁體中文 (Traditional Chinese)
- 简体中文 (Simplified Chinese)
- 日本語 (Japanese)
- 한국어 (Korean)
- Français (French)
- Deutsch (German)
- Español (Spanish)

## 📦 Installation

### Option 1: Install from your browser's store (Recommended)

- **Chrome:** [Install from the Chrome Web Store][chrome-web-store].
- **Firefox:** [Install from Firefox Add-ons](https://addons.mozilla.org/firefox/addon/facebook-feed-filter/).

[chrome-web-store]: https://chromewebstore.google.com/detail/facebook-feed-filter-remo/nemnhmkpmmehegmnjgnmgodgicehcidm

### Option 2: Chrome Manual Installation (Development)

1. Clone this repository and build both browser packages:
```bash
git clone git@github.com:Mowd/facebook-feed-filter.git
cd facebook-feed-filter
./package.sh
```

2. Open Chrome and navigate to `chrome://extensions`
3. Enable **Developer mode**
4. Click **Load unpacked**
5. Select the generated `build/chrome` directory

### Option 3: Firefox Manual Installation (Development)

1. Clone this repository:
```bash
git clone git@github.com:Mowd/facebook-feed-filter.git
cd facebook-feed-filter
```

2. Open Firefox and navigate to `about:debugging`
3. Click "This Firefox" in the left sidebar
4. Click "Load Temporary Add-on"
5. Select the `manifest.json` file from the cloned repository
6. The extension is now active! Visit Facebook to see it in action

### Option 4: Install from Release

Download the browser-specific package from the [Releases](https://github.com/Mowd/facebook-feed-filter/releases) page. Firefox uses `fb-feed-filter.xpi`; Chrome development builds use `fb-feed-filter-chrome.zip` and must be extracted before loading through `chrome://extensions`.

## 🚀 Usage

1. Once installed, navigate to [Facebook](https://www.facebook.com)
2. The extension runs automatically on the Facebook homepage
3. Click the toolbar icon to temporarily pause or resume filtering
4. Filtered content will be replaced with a subtle placeholder
5. Check the browser console for detailed filtering logs (optional)

## 🛠️ Technical Details

### How It Works

Both browser packages use the same content scripts to:
1. Monitor DOM changes using MutationObserver
2. Identify sponsored/suggested content through text matching
3. Find the complete feed unit or section container and hide it
4. Display a placeholder showing what was filtered

### File Structure

```
facebook-feed-filter/
├── manifest.json              # Canonical Firefox MV2 manifest and version source
├── extension-api.js           # Shared Firefox/Chrome API adapter
├── content.js                 # Shared filtering core
├── styles.css                 # Shared filtering styles
├── popup.html                 # Shared toolbar popup
├── popup.css                  # Shared popup styles
├── popup.js                   # Shared enable/disable setting
├── icons/                     # SVG and generated PNG icons
├── _locales/                  # Internationalization files
├── scripts/build-manifest.mjs # Generates the Chrome MV3 manifest
├── scripts/validate.mjs       # Validates manifests, locales, and API adapter
├── package.sh                 # Builds Firefox and Chrome packages
├── PRIVACY_POLICY.md          # Privacy policy
└── README.md                  # This file
```

### Cross-browser Architecture

- `content.js` contains the only copy of the filtering logic.
- `extension-api.js` normalizes Firefox Promise APIs and Chrome callback APIs.
- `manifest.json` remains the canonical version source for releases.
- Chrome-specific MV3 fields and PNG icon paths are generated during packaging.

### Performance Optimizations

- **Immediate Processing**: Handles relevant DOM mutations in a microtask before the next paint
- **Localized Scanning**: Scans only affected feed units instead of the entire document
- **WeakSet Tracking**: Prevents reprocessing of already filtered elements
- **CSS Guards**: Hides high-confidence sponsored and Reel layouts while JavaScript resolves their full container
- **Fallback Scanning**: Uses a low-frequency full scan for Facebook updates that bypass normal mutation paths

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

### Reporting Issues
- Check existing issues first
- Include browser version and console logs
- Provide steps to reproduce

### Adding Language Support
1. Create a new locale folder in `_locales/`
2. Copy `_locales/en/messages.json` and translate
3. Update detection keywords in `content.js`
4. Submit a pull request

### Development Setup
```bash
# Clone the repository
git clone git@github.com:Mowd/facebook-feed-filter.git
cd facebook-feed-filter

# Make your changes
# Test in Firefox using temporary installation

# Validate and package both browsers
./package.sh
```

The build creates:

- `fb-feed-filter.xpi` for Firefox
- `fb-feed-filter-chrome.zip` for Chrome distribution
- `build/chrome` for Chrome's **Load unpacked** development workflow

### Code Style
- Use clear, descriptive variable names
- Add comments for complex logic
- Test thoroughly before submitting PR

## 📜 Privacy Policy

This extension:
- ✅ Processes all data locally in your browser
- ✅ Does NOT collect or transmit any personal data
- ✅ Does NOT use analytics or tracking
- ✅ Does NOT require any account or sign-in

See [PRIVACY_POLICY.md](PRIVACY_POLICY.md) for full details.

## 📄 License

This project is licensed under the GNU General Public License v3.0 - see the [LICENSE](LICENSE) file for details.

## 🔄 Changelog

### Version 1.1.0
- Added a Chrome Manifest V3 build that shares the existing filtering core, popup, styles, settings, and locales with Firefox
- Added a small cross-browser API adapter for storage and internationalization
- Added generated Chrome manifests, PNG icons, validation, and dual-browser packaging
- Fixed the toolbar popup icon in Chrome packages

### Version 1.0.6
- Added a toolbar popup to temporarily pause or resume filtering
- Limited filtering to the Facebook homepage (`/`)
- Added SPA route tracking so filtering stops immediately on groups, pages, and profiles
- Restores content already filtered in the current tab when filtering is paused
- Added localized popup text for all 8 supported languages

### Version 1.0.5
- Reduced visible filtering delay with localized mutation processing from `document_start`
- Added pre-paint CSS guards for high-confidence sponsored posts and Reel layouts
- Updated Reel detection for Facebook's current singular `Reel` regions and complete section removal
- Fixed "People You May Know" cards leaving their header and outer shell behind
- Improved full feed-unit selection for sponsored posts and recommended public-group posts

### Version 1.0.4
- **Improved Sponsored Post Detection**: Added support for hidden sponsored labels referenced through `aria-labelledby`
- Added CTA-based fallback detection for ad layouts without readable sponsored text
- Improved ancestor container selection so the entire sponsored post is removed instead of only the inner ad card
- Fixed large sponsored image posts leaving the header and engagement bar behind

### Version 1.0.3
- **Updated for Facebook's new recommendation system**: Now detects and filters posts with Facebook's new recommendation markers
- Fixed language-specific recommendation text for Spanish and German
- Improved accuracy to prevent false positives

### Version 1.0.2
- **Major Performance Breakthrough**: Completely resolved lag issues when multiple recommendations appear
- Implemented batch processing for DOM operations - reduces reflows by 95%
- Added progressive hiding mechanism to prevent visual glitches
- Smart MutationObserver management prevents cascade reactions
- Uses requestAnimationFrame for optimal rendering timing
- Increased debounce time to 1000ms for better performance
- Fixed "screen tearing" issue when removing multiple posts simultaneously
- **New Feature**: Shows simple placeholder text where posts were removed
- Placeholder text supports all 8 languages with appropriate translations
- Minimal design - just gray text without borders or backgrounds
- Different messages for recommendations, Reels, and sponsored content

### Version 1.0.1
- **Critical Performance Fix**: Resolved severe performance issues causing page lag
- Fixed: More precise filtering - now only removes posts with "Follow" or "Join" buttons
- Optimized DOM queries - reduced element scanning by 90%
- Changed from scanning all span elements to only button elements
- Enhanced debounce mechanism to prevent duplicate executions
- Increased scan interval from 5s to 10s to reduce CPU usage
- Improved detection logic for Reels and recommendation buttons

### Version 1.0.0
- Initial release
- Support for filtering sponsored posts
- Support for filtering suggested content
- Support for filtering Reels
- Multi-language support (8 languages)
- Visual feedback with counters

## 🙏 Acknowledgments

- Thanks to all contributors and testers
- Inspired by the need for a cleaner Facebook experience
- Built with privacy and performance in mind

## 💬 Support

- **Issues**: [GitHub Issues](https://github.com/Mowd/facebook-feed-filter/issues)
- **Discussions**: [GitHub Discussions](https://github.com/Mowd/facebook-feed-filter/discussions)

## 🚧 Roadmap

- [x] Chrome/Edge-compatible Manifest V3 build
- [ ] Customizable filtering rules
- [ ] Whitelist/blacklist functionality
- [ ] Statistics dashboard
- [ ] Export/import settings
- [ ] More granular content filtering options

## ⚠️ Disclaimer

This extension is not affiliated with, endorsed by, or sponsored by Facebook/Meta. It's an independent tool created to improve user experience.

---

**If you find this extension helpful, please consider:**
- ⭐ Starring this repository
- 🐛 Reporting bugs and suggestions
- 🌍 Contributing translations
- 📢 Sharing with friends who might benefit
