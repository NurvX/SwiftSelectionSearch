# Swift Selection Search for Chrome

Search selected text in one click.

Select text on a web page. A small bar with search engine icons appears above the text. Click an icon to search for the text. The results open in a new tab.

**[Get it on the Chrome Web Store](https://chromewebstore.google.com/detail/hkdnoaemeocbcffhmcapdagmijgfkbnk)**

## Main functions

- **Selection bar:** Select text, then click an icon to search.
- **Right-click menu:** Search from the context menu. Your engines show in groups.
- **Groups:** Put your engines in groups, for example Research, Shopping, or Developer. Give each group a color.
- **Search with a full group:** Click a group name. Each engine in the group opens in a new tab.
- **Your own engines:** Add a search engine that has a search URL. Use `%s` for the selected text.
- **Show or hide:** Set each engine to show in the bar, in the menu, or in both.
- **Auto-copy:** Copy the selected text to the clipboard.
- **Backup:** Export your settings to a file. Import the file on a different computer.

## How to start

1. Add the extension to Chrome from the Chrome Web Store.
2. Pin the extension icon to the toolbar.
3. Select text on a web page.
4. Click a search engine icon.

To change your engines and groups, click the extension icon. The options page opens.

## How to add a search engine

1. Do a search on the website that you want to add.
2. Copy the URL of the results page.
3. In the URL, replace your search words with `%s`.
   Example: `https://www.youtube.com/results?search_query=%s`
4. On the options page, click **+ Engine** in a group.
5. Type a name and paste the URL.
6. Click **Save Settings**.

## Problems

- **An icon does not show.** An ad blocker can block some icons. Try a different icon URL, or remove the icon URL. The extension then uses the default icon of the website.
- **The bar does not show on a page.** Chrome does not let extensions run on some pages, for example the Chrome Web Store and `chrome://` pages.
- **A different problem.** [Open an issue](https://github.com/NurvX/SwiftSelectionSearch/issues/new/choose).

## Privacy

The extension does not collect data. Read the [Privacy Policy](Privacy.md).

## Support the developer

[Buy me a coffee](https://www.buymeacoffee.com/NurvX)
