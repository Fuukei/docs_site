---
title: Upgrading to Sakurairo 3.1
---

# Upgrading to Sakurairo 3.1

Test the upgrade on a staging copy of your site. The [3.1 changelog](/en/Sakurairo/Update-Log/) lists the changes.

## Before replacing the theme

1. Check that the host runs WordPress 6.0 or later and PHP 8.0 or later. See the [installation guide](/en/first-step/theme-install/) for extensions.
2. Back up the database and site files. Keep your current theme ZIP and [export the theme settings](/en/Sakurairo/Bac-Rec/). An options export alone cannot restore posts or custom theme files.
3. Record your archive page URL and the search, upload and login settings you use. Check the table below for any changes that affect your site.

| If you use… | What to check in 3.1 |
| --- | --- |
| The old Timearchive template | Open the existing page first. The legacy template path is supported. Check year and category cards, then open a post. You can select **Archive Template** when you next edit the page. |
| SM.MS comment uploads | Enter a new [S.EE key](https://s.ee/user/developers/) under **Page Options → Comment-related Options**. The upload button stays hidden until the key is saved. Existing image links stay unchanged. |
| Lsky Pro | Existing sites stay on V1. Choose V2 only if your server uses it and enter your user group’s numeric storage ID. [Upload settings](/en/Sakurairo/Pages/#image-upload-in-comments) |
| Vaptcha | Check **Vaptcha Language** under **Other Options → Login Screen and Dashboard Related Options**. V4 replaces the scene selector with a language choice. Test sign-in in a separate browser window. |
| AI annotations | Generation can make two extra requests per truncated segment. A failed attempt leaves saved annotations intact. [Annotation settings](/en/Sakurairo/AI-Annotations/) |

## Replace the theme

1. If your CDN does not yet have the 3.1 files, enable both local resource options under **About the Theme → Resource Control**. If icons or emoji still fail to load, check the separate [visual resource path](/en/Sakurairo/About-Theme/#visual-resource-path).
2. Go to **Appearance → Themes → Add New → Upload Theme**. Choose the theme ZIP containing the `Sakurairo/` folder. Confirm replacement of the installed theme.
3. Clear the page and browser caches and reload the site. If your release candidate already shows `3.1.0`, WordPress may skip the update notice. Use the manual replacement procedure above.

## Check the result

- **Archives.** Compare your existing page with the [archive settings](/en/Sakurairo/Templates/#archive-31). If a year or category looks stale, use **Refresh Archive** as an administrator. Check your friend-link groups and homepage totals too.
- **Search.** Search for a published page as an administrator and again while signed out. Page visibility depends on **Only administrators can search pages**. Try the filters and the second results page.
- **Navigation.** With PJAX on, open an article from halfway down the homepage. Use Back and Forward to check the scroll position on each page. Repeat with the last search result.
- **Editor.** Preview a post containing old cards or callouts before saving. You can keep existing blocks or [transform them individually](/en/Sakurairo/Short-Code/).
- **Comments.** If you have upload permission, attach a test image twice and check the previews before submitting.

If you need to roll back, reinstall the previous ZIP and clear the page cache. Restore the matching settings or the full staging backup if you changed site data during testing.
