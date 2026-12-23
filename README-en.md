# Note Calendar - Obsidian Calendar Plugin

[中文](README.md) | **English**

[![GitHub release](https://img.shields.io/github/v/release/Is-Ming/obsidian-note-calendar)](https://github.com/Is-Ming/obsidian-note-calendar/releases)
[![Downloads](https://img.shields.io/github/downloads/Is-Ming/obsidian-note-calendar/total)](https://github.com/Is-Ming/obsidian-note-calendar/releases)
[![License](https://img.shields.io/github/license/Is-Ming/obsidian-note-calendar)](LICENSE)

This plugin is listed in the [Obsidian Community Plugin marketplace](https://github.com/obsidianmd/obsidian-releases). Feedback and suggestions are welcome.

A lightweight calendar plugin for Obsidian: displays Gregorian dates, the lunar calendar, solar terms, Chinese statutory holidays and workday adjustments in a monthly view, automatically associates vault notes with their creation/modification dates, and lets you create daily, weekly, monthly, quarterly, and yearly notes with one click.

![Calendar view](assets/calendar.png)

## Features

1. **Calendar View**: Monthly view showing week numbers, Gregorian dates, lunar dates, festivals, solar terms, and holiday/workday markers, with light and dark themes.
2. **Note Association**: Automatically scans vault notes and marks them on the calendar by creation/modification date (green = new, blue = updated).
3. **Note Creation**: Supports five note types: daily, weekly, monthly, quarterly, and yearly. Each type has its own configurable title format and save path. The dialog supports path filtering and a tree-style folder picker.
4. **Quarterly Display**: Shows the current quarter in the calendar header, with numeric (Q1), seasonal (Spring), or custom naming and an adjustable first-quarter start month.
5. **Appearance Customization**: Theme color can follow Obsidian's accent color or be set manually; weekend color, font, and font size are customizable, with one-click reset to defaults.
6. **Template Support (optional)**: Integrates with Templater to auto-apply templates when creating the five note types. Not installing Templater does not affect any existing feature.

## Installation

### Method 1: Manual Installation

1. **Download the plugin**: Download the latest `note-calendar.zip` from [Releases](https://github.com/Is-Ming/obsidian-note-calendar/releases).
2. **Copy to the plugins folder**: Unzip `note-calendar.zip` and place the `note-calendar` folder under your vault's `.obsidian/plugins/` directory. The final structure should be:

   ```
   .obsidian/plugins/note-calendar/
   ├── main.js
   ├── manifest.json
   └── styles.css
   ```

   Alternatively, download `main.js`, `manifest.json`, and `styles.css` from the Release and put them in that folder directly.
3. **Enable the plugin**: Open the plugin list in Obsidian settings, find and enable "Note Calendar".

### Method 2: Install from the Community Plugin Marketplace

1. **Open the marketplace**: Go to Obsidian settings and open the Community Plugin marketplace.
2. **Search**: Search for "Note Calendar".
3. **Install and enable**: Click "Install", then click "Enable" once installation completes.

## Quick Start

- After enabling, the calendar opens automatically in the right sidebar. You can also run the command "Toggle calendar view" (切换日历视图) from the command palette to show/hide it.
- Click `‹‹` `‹` `›` `››` to navigate between months/years, click `今` (Today) to jump back to today, and click any date to view its notes.
- The `+`, `周`, `月`, `季`, `年` buttons at the top of the note list create daily, weekly, monthly, quarterly, and yearly notes respectively. You can edit the title and save path in the dialog.
- Click a note title to open the corresponding file. The calendar refreshes automatically when notes are created, modified, renamed, or deleted.
- Run the command "Rescan notes" (重新扫描笔记) from the command palette to manually rebuild the note cache when needed (normally the cache is maintained automatically via file events).

![Create note dialog](assets/create-dialog.png)

## Plugin Settings

Settings are grouped, and each group can be collapsed/expanded by clicking its heading. A "Reset to defaults" button at the bottom resets all settings.

![Settings panel](assets/settings-overview.png)

### Appearance

- **Theme Mode**: Follow Obsidian / Dark / Light
- **Week Start Day**: Sunday or Monday
- **Weekend Color**: Color used for Saturday and Sunday; click the ⟳ button to reset
- **Follow Obsidian Accent Color**: When enabled, the theme color follows Obsidian's accent color in real time (Settings → Appearance → Accent color), and the Theme Color option below is hidden
- **Theme Color**: Color for today, selected state, and holidays; click the ⟳ button to reset
- **Font**: Default, Microsoft YaHei, SimSun, SimHei, Arial, Helvetica, Verdana, Tahoma, Segoe UI (9 options)
- **Font Size**: 10–20px

### Display

- **Show solar holidays / Show workday adjustments / Show lunar dates / Show lunar festivals / Show solar terms / Show quarter**: independent toggles

### Quarterly Display

- **Quarter Mode**: Numeric (Q1) / Seasons (Spring) / Custom naming
- **First Quarter Start Month**: Set which month the first quarter begins (seasonal or custom mode only)
- **Custom Quarter Names**: Comma-separated, exactly 4 names; missing names are auto-padded with a notice

### Note Type Settings (Daily / Weekly / Monthly / Quarterly / Yearly)

- **Title Format**: Configurable per type; supported variables:
  - Daily: `YYYY`, `MM`, `DD`
  - Weekly: `YYYY`, `{week}`
  - Monthly: `YYYY`, `MM`
  - Quarterly: `YYYY`, `{quarter}`
  - Yearly: `YYYY`
- **Default Folder Path**: Configurable per type; the input supports filtering, and the 📁 button opens a folder picker to auto-fill
- **Template File**: Configurable per type (requires Templater, see "Template Support" below); click the button to pick a file. The input border turns red when the path is invalid

### Note Scanning

- **Scan Directory**: Limit scanning to notes under a specific folder (leave blank for the whole vault). Independent from note creation paths. Supports the 📁 folder picker.
- **Manual Scan**: Click the "Scan" (扫描) button to rescan all notes immediately.

## Template Support (Templater, optional)

This plugin optionally integrates with Templater: templates are auto-applied when creating daily, weekly, monthly, quarterly, and yearly notes. **Not installing Templater does not affect any existing feature.**

**Prerequisite**: Install and enable the [Templater](https://github.com/SilentVoid13/Templater) community plugin.

**Setup**:

1. Create a template file using Templater syntax (a regular `.md` file; it does not need to live inside Templater's template folder), e.g. `templates/daily.md`:

   ```markdown
   ---
   created: <% tp.date.now("YYYY-MM-DD HH:mm") %>
   type: daily
   ---

   # <% tp.file.title %>
   ```

2. Open this plugin's settings → Daily Note Settings → **Template File**, and enter the file path (or click the button next to it to pick the file in a dialog)
3. Click the corresponding note type button in the note list (`+` for daily, `周`/`月`/`季`/`年` for weekly/monthly/quarterly/yearly) — the note content will be the rendered template

![Templater template file setting](assets/templater-setting.png)

**Behavior Notes**:

- Leaving the template path blank = create an empty note (default behavior, same as when Templater is not installed)
- `<% tp.file.title %>` is replaced with the final title confirmed in the creation dialog
- If the template file is missing or rendering fails: an empty note is kept and a notice is shown; the creation flow is never interrupted
- If you enable Templater's "Folder Templates" pointing at the same folder, this plugin automatically skips its own template application to avoid duplicated content (recommended to configure only one side)

## FAQ

**Q: Why is there no "休 / 班" marker for a certain year, and why don't weekend colors follow workday adjustments?**
Statutory holiday and workday adjustment data comes from the bundled `lunar-javascript` library. It is not fetched online and updates with plugin releases each year. If a year has no holiday markers, the data in your plugin version does not cover that year yet — upgrade to a newer plugin version.

![2027 Spring Festival holiday and workday markers](assets/calendar-2027.png)

**Q: Why do weekend colors change?**
Weekend colors follow workday adjustments: a weekend that is a workday shows the regular weekday color, and a weekday that is a holiday shows the weekend color.

**Q: The calendar doesn't show up after enabling / I want to hide it temporarily.**
The calendar opens automatically in the right sidebar when the plugin is enabled. Afterwards, run the command "Toggle calendar view" (切换日历视图) from the command palette to show or hide it.

**Q: My notes don't appear on the calendar.**
Check Settings → Note Scanning → Scan Directory to see whether the scope is restricted (leave blank for the whole vault), then click "Scan" or run the command "Rescan notes" (重新扫描笔记).

**Q: I also use Templater's Folder Templates and content is duplicated.**
Configure templates in only one place: either Templater's Folder Templates or this plugin's template file setting. This plugin automatically skips its own template when it detects Folder Templates targeting the save folder.

## Compatibility

- Minimum Obsidian version: 1.5.8
- Desktop only (`isDesktopOnly: true`)

## Changelog

### v1.4.3 — 2027 Holiday Data & Documentation Improvements (2026-12-23)

- Upgraded `lunar-javascript` to 1.7.9, adding 2027 statutory holiday and workday adjustment data
- Removed the redundant `lunar.js` copy from the repository (the build now uses the npm package directly and inlines it into `main.js`)
- Rewrote the READMEs (Chinese & English) with screenshots, FAQ, and build instructions; full changelog moved to [CHANGELOG.md](CHANGELOG.md)

### v1.4.2 — Bug Fixes (2026-09-24)

- Removed the plugin-name heading at the top of the settings page (Obsidian already displays the plugin name)
- Settings headings and inline styles now follow Obsidian's official DOM API guidelines

See [CHANGELOG.md](CHANGELOG.md) for the full history, and [Releases](https://github.com/Is-Ming/obsidian-note-calendar/releases) for releases.

## Development & Build

```bash
npm install
npm run dev    # watch source and build for development
npm run build  # type check + production build, outputs main.js
```

- Source code lives in `src/`; build configuration is in `esbuild.config.mjs`.
- Lunar and holiday data is imported via the npm package `lunar-javascript` and bundled into `main.js` by esbuild, so the plugin is fully self-contained.

## Dependencies & Credits

- [lunar-javascript](https://github.com/6tail/lunar-javascript) (MIT): lunar calendar, solar terms, festivals, and statutory holiday data; docs at [6tail.cn](https://6tail.cn/calendar/api.html)
- [Templater](https://github.com/SilentVoid13/Templater) (optional): note template rendering

## Feedback

This is a personal side project. Please use [GitHub Issues](https://github.com/Is-Ming/obsidian-note-calendar/issues) to report problems or suggest features.

## TODO List

The following features are planned for future iterations (in no particular order). Contributions are welcome!

- [ ] Bug fixes and optimizations (ongoing)
- [ ] Traditional Chinese almanac (老黄历) display
- [ ] Calendar switching for specific audiences
    - [ ] Buddhist calendar display
    - [ ] Taoist calendar display
- [ ] Multi-view support: switch between month, week, and year views
- [ ] Multi-container calendar: main-area workspace and independent pop-out window
    - [ ] Main-area tab workspace (side-by-side layout)
    - [ ] Open the calendar as an independent floating window to check daily tasks/files, with one click back to the main window
- [ ] Task calendar integration
    - [ ] Support the Tasks plugin
- [ ] Internationalization (i18n)
- [ ] Mobile support

## License

[MIT](LICENSE) © Ming
