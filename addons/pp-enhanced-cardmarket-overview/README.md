# Enhanced Cardmarket Overview

A Chrome extension that adds 30-day average prices, rarity icons, gallery layout controls and quicker product navigation to Cardmarket. Built for Pokémon singles pages on the English site.

This is an independent project and is not affiliated with or endorsed by Cardmarket.

## Privacy Policy

_Last updated: 27 December 2026_

### Summary

The developer does not receive any of your data. The extension has no developer server, analytics, advertising or tracking. Everything it saves stays in your browser.

### What the extension reads

On `www.cardmarket.com` pages only, it reads page content such as card names and numbers, set titles, prices, rarity information and links. It uses this to display and arrange information on the page.

### What the extension stores

It saves the following in your browser's local storage for `www.cardmarket.com`:

- **Price cache:** for each fetched card, the 30-day average price, rarity name and icon, set title, fetch status and time of the fetch, under a key derived from the set title and card number.
- **Last fetch time.**
- **Your settings:** hidden or visible card titles, number of columns, results per page and the reverse holo price multiplier.

Because this is the website's own local storage area, scripts running on cardmarket.com are technically able to read these entries.

### Network requests

The extension sends requests only to `www.cardmarket.com`:

- When you click **Fetch 30d Prices** or **Refetch Fails**, it loads the product pages of the cards concerned. If a request fails, it opens the first failed page in a new tab.
- On Singles pages, it automatically runs one Cardmarket product search for the set name to show related products.

Your browser sends these requests like any other visit to Cardmarket, including your Cardmarket cookies. The extension does not read or store those cookies or your login details. Cardmarket handles the requests under its own privacy policy.

### Sharing and selling

No user data is sold, transferred to third parties, used for advertising, or used to assess creditworthiness.

### Retention and deletion

Stored data stays until you delete it. Cached prices are marked as outdated after 6 hours but are not removed automatically. To delete everything, clear the site data for `cardmarket.com` in your browser settings (this also signs you out of Cardmarket). Uninstalling the extension alone does not remove this data.

### Limited Use

The use of information by this extension adheres to the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/user-data-faq), including the Limited Use requirements.

### Changes

Changes to this policy will be published here with a new date.

### Contact

Questions about this policy can be raised as an issue on this project's GitHub repository.
