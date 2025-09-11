# Advanced settings

The extension has sensible defaults for Sonarr, Radarr, Lidarr, and Readarr, but you can override them if your instance behaves differently or if you’re running an older version.

---

## Search path

- Defines the URL path to the search page.  
- For Sonarr and Radarr this is usually `/add/new`.  
- Only change this if the Servarr developers change their URLs or if your reverse proxy setup alters the path.

---

## Search input selector

- jQuery selector used to find the search box in the Servarr UI.  
- The extension types the search term into this element and triggers the input event.  
- Normally auto-detected from your Servarr version if you’ve provided an API key.

---

## Other advanced fields

- **Search input wait (ms)**: how long to wait for the search box to appear.  
- **Search input max attempts**: how many retries before giving up.  
- **Defer (ms)**: per-integration delay before looking for containers (useful for slow SPAs like Trakt).

You should only touch these if you’re debugging an integration or using a non-standard Servarr build.