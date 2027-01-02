---
title: Global Options
---

# Global Options <Badge type="warning" text="3.1 RC" />

## Appearance Options

### Theme Color  
Set the site’s primary theme color.

### Accent Color  
Set the site’s accent color, used to complement the primary theme color.

### Extract Theme Color from Cover Random Image  
When enabled, the primary theme color is dynamically extracted from the current cover image.

### Extract Accent Color from Featured Image  
Similarly, extract an accent color from each post’s featured image.  
When enabled, post cards on the home page use this color for highlights; on single-post pages, elements (links, blockquotes, etc.) use the featured-image color.

## Dark Mode

![](/global/dark_mode.png)

The theme supports dark mode, which can be toggled via the switch in the lower-right corner.

### Dark Mode Theme Color  
Set the primary theme color for dark mode (i.e. “night mode”).

### Dark Mode Auto-Switch  
Enable automatic switching between light and dark modes.

#### Auto-Switch Strategy  
> Once auto-switch is enabled, choose one of:
- **Client Local Time**: Dark mode from 22:00 to 07:00 (local time).  
- **Follow Client Preference**: Mirror the user’s OS/browser setting.  
- **Always On**: Dark mode permanently enabled unless overridden by client.

### Dark Mode Image Brightness  
Adjust the brightness of images in dark mode.  
> Drag the slider; recommended range **0.6–0.8**.  
> ![0.4](/global/04.png) value `0.4` ![1](/global/1.png) value `1`

### Dark Mode Component Opacity  
Adjust the opacity of UI components in dark mode.  
> Drag the slider; recommended range **0.6–0.8**.  
> ![0.2](/global/d02.png) value `0.2` ![1](/global/d1.png) value `1`

### Dark Mode Background Opacity  
Adjust the background opacity in dark mode.  
> Drag the slider; recommended range **0.6–0.8**.  
> ![0.2](/global/b02.png) value `0.2` ![1](/global/b1.png) value `1`

## Other Appearance Options

### Memorial Mode  
When enabled, applies a global black-and-white filter—useful for commemorative occasions.

### Loading Placeholder SVG  
Set a custom SVG to display as the site’s loading indicator.  
![](/global/loading.gif)

## Font Options

### Global Text Options

#### Body Text Font Weight  
Adjust the font weight for non-emphasized text.  
> Drag the slider; recommended **300–500**.

#### Body Text Font Size  
Adjust the base font size for body text.  
> Drag the slider; recommended **15–18px**.  
> ![10](/global/10px.png) value `10` ![20](/global/20px.png) value `20`  
> (Avoid excessively large sizes unless designing for seniors.)

### External Fonts

#### Import External Font  
Enter the URL of a hosted font file (`.ttf`, `.woff`, `.woff2`, etc.).  
> Upload or convert your font to `.woff2`, host it somewhere accessible, then paste the URL here.  
> In **Font Name**, enter the font’s internal name for use elsewhere.

[Font not applying?](/en/first-step/q&a/#my-custom-images-fonts-etc-are-not-working-what-should-i-do)

#### Google Fonts API URL

The default host is `fonts.googleapis.com`. For a Google Fonts CSS2 mirror, enter the hostname only. Omit the `https://` prefix, path and query parameters.

#### Google Font Names

Copy the family names from [Google Fonts](https://fonts.google.com/). Separate families with `|`. Spaces and `+` signs both work within a name.

Version 3.1 accepts the previous format. For example, `|ZCOOL+XiaoWei|Ma+Shan+Zheng` and `ZCOOL XiaoWei|Ma Shan Zheng` load the same two families.

## Navigation Menu Options

> [!NOTE]  
> Edit your menu structure in **WP Dashboard → Appearance → Menus**.  
> Drag and drop to reorder; sub-items appear under their parent.  
> The theme supports up to two menu levels.

> [!NOTE]  
> You need to first create a new menu at `Appearance → Menus → Edit Menus`,  
> then assign your newly created menu at `Appearance → Menus → Manage Locations` (appears after creation),  
> otherwise the navigation bar may not display properly!  

### Menu Style

#### Dynamic Island (rounded corners supported)  
- ![](/options/nav_menu_style_iro.webp)  
  - **Centered** example:  
    ![](/global/iro_nav.png)  
  - **Spaced** example:  
    ![](/global/iro_nav_dist.png)

#### Sakura  
- ![Sakura](https://s.nmxc.ltd/sakurairo_wiki/help/sz20.png)  
  - **Spaced** (no corners):  
    ![](/global/sakura_nav.png)  
  - **Standard** (with corners):  
    ![](https://s.nmxc.ltd/sakurairo_wiki/help/sz18.png)

### Dynamic Island Layout  
Choose “Centered” or “Spaced” for the Dynamic Island style (default: Centered).

### Menu Border Radius  
Set the corner radius around each menu item (default: 50).

### Sakura-Style Navbar Options

#### Navbar Width Style  
Choose “Spaced” or “Standard” (see examples above).

#### Menu Item Alignment  
Align items left, center, or right (default: Right).

#### Item Spacing  
Adjust the horizontal padding between menu items.

### Menu Font  
Select a font (including any imported external font).

### Text Logo Option  
Enter text to display as a logo at the left of the menu.  
![](/global/word_logo.png)

### Random Cover Toggle Button  
Enable a dice 🎲 icon in the navbar to let users randomize the cover image (only when cover is enabled).

### User Menu in Navbar  
Show the user’s avatar in the navbar; hover to reveal profile links. On mobile, shows in the bookmark bar on non-post pages.

### Shuoshuo shortcut {#quick-post}

Enable **Nav User Menu** and then **Shuoshuo shortcut** in Navigation Menu Options. The shortcut is off by default. Users who can publish posts will see **New Shuoshuo** in the desktop avatar menu and the mobile bookmark menu. It opens [Quick Post](/en/Sakurairo/Templates/#shuoshuo) in the dashboard.

### Logged-Out Avatar  
Set the default avatar for guests (square image recommended).

## Widget Panel & Frontend Background

#### Widget Button Border Radius  
Adjust button corner radius in the widget panel (recommended: 10).

#### Panel Border Radius  
Adjust the corner radius of the widget panel itself (recommended: 10).

#### Widget Panel Font  
Specify a font for the widget panel (import via Global Fonts first).

#### WP Widget Area & Light/Dark/Font Toggle  
![](/global/widgets.jpg)  
This screenshot shows, in order:  
WP Widgets Area, Font Toggle, Frontend Background Toggle, Dark/Light Toggle.  
You can disable any of these. Frontend Background Toggle lets you switch the background image—configure below.  
Customize widget contents in **WP Dashboard → Appearance → Widgets**.

### Frontend Background

#### Background Scaling Mode  
Choose **Cover**, **Contain**, or **Auto** (default: Auto).  
- **Cover**: scale to fill the screen.  
- **Contain**: tile from the center outward.

::: warning
If you’ve enabled “Cover & Frontend Unified,” select **Cover**.
:::

#### Background Blur  
Toggle blur effect on the frontend background.

#### Background Picker  
Select images for each background option in the toggle menu.

#### Background Opacity  
Adjust background opacity.  
> Drag the slider; recommended **0.6–0.8**.

## Frontend Fonts

Choose which fonts correspond to the two style-switch buttons in the widget panel (import fonts in Font Options).

#### Default Font / Style A  
Set the default font or the “A” style font.

#### Style B Font  
Set the “B” style font.

## Footer Options

### Local music library {#local-library}

1. Upload audio files you have permission to share to a dedicated folder. MP3, FLAC, M4A, OGG and WAV are supported.
2. Enable **Use Local Music Library** and set **Local Music Library Path** to the absolute path on your server, for example `/var/www/html/wp-content/bgm`. This works even when the online player is off.
3. Reload the page and open the footer player. By default it scans subfolders and sorts tracks by path. To play a selection in a specific order, save a `playlist.json` file in the library folder.

```json
[
  "spring.mp3",
  { "file": "live/rain.ogg", "name": "Rain", "artist": "Example" }
]
```

Use paths relative to the library folder. The list includes only the named tracks. A matching `spring.lrc` takes priority over embedded lyrics. The player uses embedded artwork first, then a matching image such as `spring.webp`.

### Footer Music Player  
Choose a music service under **Global Options → Footer Options → Footer Player**.  
Supports:  
- NetEase Cloud Music  
- KuGou Music  
- QQ Music

::: warning
Due to NetEase restrictions, if the player doesn’t load, obtain and supply valid cookies.  
QQ Music may not work on overseas servers or accounts.  
With NetEase cookies, more songs will appear (otherwise limited to ~10).
:::

### Custom MetingAPI or Playlist File  
By default the theme uses its built-in MetingAPI. You may specify your own API (e.g. a containerized [Meting-API](https://github.com/metowolf/Meting-API) deployment) or a static JSON playlist.  
Provide a JSON array of track objects (no trailing comma after the last `}`):
```json
[
  {
    "name": "Song Title",
    "artist": "Artist Name",
    "url": "https://…/track.mp3",
    "cover": "https://…/cover.jpg",
    "lrc": "https://…/lyrics.lrc"
  }
  // additional tracks…
]
```
Alternatively fetch a public playlist via `apiurl?server=<provider>&type=playlist&id=<playlist_id>`.

### Footer Player Proxy  
(Optional) Set an HTTP proxy for the music player (see [libcurl CURLOPT_PROXY](https://curl.se/libcurl/CURLOPT_PROXY.html)).

### Playlist ID  
Specify the playlist or album ID for the footer player.

### Player Mode  
Choose play order: sequential or shuffle.

### Preload Resources  
Enable preloading of lyrics or audio files.  
::: warning
Preloading may slow initial page load—disable if you use loading animations and experience delays.
:::

### Default Volume  
Set the player’s initial volume (recommended **0.4–0.6**).

### NetEase Music Cookies  
Supply a valid NetEase Cloud Music cookie string for smoother playback.  
1. Open DevTools → Network in your browser while logged into NetEase Music.  
2. Refresh (Ctrl+F5) and inspect the first music.163.com request’s headers for the `cookie` value.  
3. Paste the cookie string (omit `"cookie:"`) here.

### Footer Sakura Animation  
Enable a rotating sakura icon at the bottom of the page.  
![](https://s.nmxc.ltd/sakurairo_wiki/help/sz26.png)

### Footer Layout  
- **Centered**  
  ![](/global/footer_center.png)  
- **Two Columns**  
  ![](/global/footer_coloumn.png)

### Footer Info  
Enter HTML to display arbitrary footer text (e.g. copyright, licenses).

### Footer Text Font  
Specify the font for footer text (e.g. `Noto Serif SC`).

### Load & Performance Query  
Display page load time and server load info.  
![](/global/query.png)

### UpYun Alliance Logo  
Show the UpYun Alliance logo at the footer.

### Additional Footer Code  
Insert custom HTML/JS (e.g. ICP record, analytics). Note that PJAX may require reloading these scripts per page—see PJAX Options.

### Yiyan (Quote)

#### Footer Yiyan (Random Quotes)  
Enable a random quote at the bottom of the page.  
![](/global/yiyan.png)

#### Yiyan API URL  
Specify the endpoint for your random quote service.

## Site Search Options

Open **Global Options → Search Options**. The navigation search icon opens the desktop search panel. On mobile, open the navigation menu and type in the search field. Submit your query to open the full results page.

### Search filters

Enable **Search Filter** to show counts when at least two content types are available. Select one or more types to narrow the results. **All** clears the selection. Each page shows up to ten matches.

| Option | Default | Effect |
| --- | --- | --- |
| Search Filter | Off | Adds type filters to the results page |
| Show shuoshuo in search results | On | Includes short status posts alongside regular posts |
| Show pages in search results | On | Includes pages for users who can search them |
| Only administrators can search pages | On | Turn off to include pages for visitors |
| Pinned contents will show at the top of the search results | On | Lists matching sticky posts first |

Enter comma-separated IDs such as `12,34` under **Exclude some content in search results** to omit posts, pages or Shuoshuo from results and suggestions. Find an ID in the editor URL. For example, `post.php?post=1105&action=edit` identifies item `1105`.

### Live Search

Turn on **Live Search** to see suggestions as you type. The results page works with this switch off. When a suggestion tab has focus, use the left and right arrow keys to change tabs, or Home and End to jump to the first and last tabs. Press Escape to dismiss the panel.

- **Enable Search Content Preview** shows an excerpt where available. Pages appear by title.
- **Live Search Comment Support** includes approved comments on searchable content. Private comments show a placeholder. Comments are available only in live suggestions.
- The live index is cached for an hour. If a new post is missing, submit the search to check the full results. If visitors cannot find a page you can see, check the administrator-only setting above.

## Extra Options

### Effects & Animations

#### Preload Animation  
Enable built-in preload animation (default: off). You can customize its color.  
![](https://s.nmxc.ltd/sakurairo_wiki/help/sz29.png)

#### Blur Transition Duration  
Set the duration (ms) of the preload blur effect; `0` to disable.

#### Sakura Falling Effect  
Enable sakura petals animation (default: off). Choose from several density presets.  
![](/global/sakura.png)

### Particle Effects  
Enable particle background effects. Best used with unified cover/frontend background.  
> Advanced users can supply custom JSON config for personalized particles.

### Features

#### PJAX Partial Page Loading

PJAX replaces the main content when you follow internal links. Back and Forward restore the scroll position for each visit, even when the same page appears twice in your history. Dashboard links, downloads and links set to open in a new tab use normal browser navigation.

#### PJAX Persistent Resources  
Enter one resource URL per line. The theme accepts relative and absolute URLs for scripts and styles you want to reload after each PJAX navigation.

#### NProgress Loading Bar  
Show a top-of-page loading bar on navigation.

> Provides visual feedback during page loads.

### Smooth Scrolling  
Enable smooth scroll behavior site-wide.

### CAPTCHA

Use [Other Options](/en/Sakurairo/Others/#login-captcha) to configure login verification. [Comment settings](/en/Sakurairo/Pages/#comment-captcha) have a separate control for guest comments.

#### Pagination Mode on Home  
Choose between:
- **Ajax Load**  
  - Auto-load next page: set delay before loading.
- **Prev/Next Links**

#### Next-Page Placeholder SVG  
Set the SVG URL displayed while loading the next page.  
![](https://s.nmxc.ltd/sakurairo_vision/@3.0/basic/puff-load.svg)

#### Avatar Fallback Image  
URL of the image to show when avatars fail to load (comments, navbar, links page).

#### Image Fallback  
URL of the image to show when any other images fail to load.
