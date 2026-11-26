# Privacy Policy: Swift Selection Search

**Last update: November 26, 2026**

This policy tells you how the Swift Selection Search extension for Google Chrome ("the extension") uses data.

## Summary

- The extension does not collect personal data.
- The extension does not use analytics, tracking, cookies, or advertisements.
- The developer does not receive data from the extension.
- Your settings stay in your browser.

## Data that the extension uses

### Selected text

When you select text on a web page, the content script reads the selected text. The extension uses this text only to make a search URL. The extension does not keep the text.

When you click a search engine icon or a menu item, the extension opens a new tab with the search URL. This sends the selected text to that search engine. The privacy policy of that search engine applies to this search.

### Settings

The extension saves your settings in `chrome.storage.local` on your computer. The settings are:

- Your search engines, their URLs, and their icon URLs.
- Your groups and group colors.
- The on and off options of the extension.

The options page has a **Push to Chrome Sync** button and a **Pull from Chrome Sync** button. When you click one of these buttons, the extension copies your settings to or from `chrome.storage.sync`. Chrome then syncs the settings with your Google account. The extension does this only when you click the button.

The **Export to File** button saves your settings to a file on your computer. The extension does not send this file anywhere.

### Search engine icons

The extension shows an icon for each search engine. To get the icon, your browser loads the icon file from the website of the search engine, for example `https://www.google.com/favicon.ico`. This request does not include your selected text.

## Permissions

| Permission | Why the extension uses it |
| --- | --- |
| Access to all websites (`<all_urls>`) | The content script shows the search bar when you select text on a web page. The script reads only the selected text. |
| `storage` | The extension saves your settings. |
| `contextMenus` | The extension adds a "Search for" item to the right-click menu. |
| `clipboardWrite` | The Auto-copy option copies the selected text to the clipboard. This option is off by default. |

## Data sharing

The developer does not sell, rent, or share data. The developer does not get data from the extension.

## Children

The extension does not collect data from any person, including children.

## Your choices

- Turn off the search bar, the right-click menu, or a group on the options page.
- Remove your settings: remove the extension, or clear the extension data in Chrome.
- Remove the extension at any time on the `chrome://extensions` page.

## Changes to this policy

If this policy changes, the developer will update this page and the "Last update" date.

## Contact

Ask a question or report a problem on GitHub:
https://github.com/NurvX/SwiftSelectionSearch/issues
