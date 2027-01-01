---
title: Templates
---

# Templates <Badge type="warning" text="3.1 RC" />

This theme offers several page templates. To use one, create a new page in **Dashboard → Pages**, then under **Page Attributes** select your desired template:

- **Block Editor**  
  ![](/templates/tampletes.png)  
- **Classic Editor**  
  ![](/templates/temp.png)

## Friend Links Template

1. Create a new page and under **Page Attributes → Template**, choose **Friend Links Template**.  
2. In the Dashboard sidebar, go to **Links**.  
3. Click **Add New**, fill in **Name**, **URL**, **Description**, and under **Advanced**, enter an image URL in **Image Address**.  
4. Assign each link to one or more link categories to group them:  
   ![](/templates/fl_cate.png)  
5. View your page using the Friend Links template—the links will display in a list:  
   ![](/templates/flinks.png)

### Sorting Friend Links

To change how links are ordered, go to **Theme Options → Page Options → Template Page Options** and choose your sort mode.

Category priority controls the order of groups. Higher numbers come first. A group with priority `0` appears before any group with no priority. Empty groups and groups without visible links are hidden.

## Anime-Tracking Template

1. Create a new page and select **Anime-Tracking Template** under **Page Attributes → Template**.  
2. In **Dashboard → iRO Theme Options → Page Options → Template Page Options → Anime-Tracking Source**, pick a source (Bilibili, MyAnimeList, or Bangumi).  
3. Configure the chosen source (see below). The page will then display your anime watchlist:  
   ![](https://s.nmxc.ltd/fuukei_docs/sakurairo/setting/tp-animelist.png)

### Bilibili Configuration

1. Enter your **Bilibili UID** in the option.  
2. *(Optional)* To show progress, paste your Bilibili **cookies**:  
   - Go to Bilibili’s homepage and open DevTools (F12).  
   - In **Network**, filter by your UID and copy the **cookie** header from one request.  
     ![](/templates/cookie.png)

### MyAnimeList Configuration

- Enter your MyAnimeList username (the part after `/profile/`). You can also adjust the display order here.

### Bangumi Configuration

- Enter the numeric ID from your Bangumi profile URL.

## Bilibili “Watching” Template

1. Create a new page and choose **Bilibili “Watching” Template** under **Page Attributes → Template**.  
2. In **iRO Theme Options → Page Options → Template Page Options → Bilibili UID**, enter your UID.  
3. (Optional) For episode progress, paste your Bilibili **cookies** using the same DevTools method as above.  
4. The page will show your current watching list:  
   ![](https://s.nmxc.ltd/fuukei_docs/sakurairo/setting/tp-movielist.png)

## Bilibili Favorites Template

1. Create a page and choose **Bilibili Favorites Template** under **Page Attributes → Template**.  
2. In **iRO Theme Options → Page Options → Template Page Options → Bilibili UID**, enter your UID (cookies optional).  
3. The page will display your favorite videos:  
   ![](/templates/fav_demo.png)

## Steam Library Template

See the dedicated guide: [Steam Library Template Usage](/en/Sakurairo/Steam/).

<span id="timeline-archive-template"></span>

## Archive Template {#archive-31}

1. Create a page and choose **Archive Template** in the page settings. If your site already has a Timearchive page from 3.0.2 or 3.0.4, keep the existing page and its URL. The theme also recognizes `user/page-timearchive.php`.
2. In **Page Options → Template Page Options → Archive Template Settings**, choose **Show Date Archive** and **Show Category Archive** independently. Both start enabled.
3. Open a year or category card to browse posts by month. Category cards preview up to five recent posts. With JavaScript disabled, a card links to the corresponding WordPress archive.

If both switches are off, the page displays its own content or an empty state. With a section enabled, administrators can click **Refresh Archive** at the bottom to rebuild stale data. The archive lists published posts. Shuoshuo has its own timeline.

## Shuoshuo timeline {#shuoshuo}

Open **Shuoshuo → Quick Post** in the WordPress dashboard. Add text, up to nine image URLs, or both. Use **Manage Shuoshuo** for quick edits or bulk deletion.

Add the archive URL to your navigation menu. With pretty permalinks it is normally `/shuoshuo/` under your site address. The page groups posts by month and loads ten at a time. If it returns 404 after setup, save **Settings → Permalinks** once and try again.

The [optional Quick Post shortcut](/en/Sakurairo/Global/#quick-post) is for authors. Visitors can open the timeline without that shortcut.
