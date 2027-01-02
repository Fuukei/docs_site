---
title: About the Theme
---

# About the Theme <Badge type="warning" text="3.1 RC" />

## Version Info

![Logo and version numbers in the theme dashboard](/about_theme/ver_info-en.png)

This panel shows the logo, theme version and internal version. Several candidate builds can report `3.1.0`, so check the ZIP filename when switching builds.

## Update Related

### Theme Update Source

![](/about_theme/upgrade_source.png)

You can check and update the theme directly from the WordPress dashboard.

- If your server is located in mainland China and has difficulty accessing GitHub, you can switch to an alternative update source.

- When using the official source, you can choose the update channel.

## Resource Control

For [3.1 candidate testing](/en/first-step/upgrade-3-1/), enable local delivery of both key and other frontend resources. If scripts or styles still look outdated, clear the page and browser caches. The visual resource base path is a separate setting.

### Provide Key Frontend Resources Locally

Enabled by default. Key resources refer to those whose loading performance significantly affects user experience.

### Provide Other Frontend Resources Locally

Less important frontend resources in the theme folder.

### Load Third-Party Libraries via Public CDN

If disabled, third-party dependencies bundled with the theme scripts will be loaded from the same source as the key frontend resources.

### Public CDN Path

![](/about_theme/public_cdn.png)

You can choose **wafpro** or **jsDelivr** as the public CDN path for your theme.

### Visual Resource Path

Version 3.1 defaults to `https://s.nmxc.ltd/sakurairo_vision/@3.1/`. If that directory is unavailable during the preview, you can temporarily use `https://s.nmxc.ltd/sakurairo_vision/@3.0/`.

An upgrade keeps your custom base URL. If images still fail to load after you change it, check the separate URLs for loading indicators and the dashboard background. If you host a mirror, include the trailing `/` and copy the full [Sakurairo Vision](https://github.com/Fuukei/Sakurairo_Vision) directory structure, including icons, backgrounds and emoji. Check the homepage and comments after switching.

::: tip Public visual paths provided by third parties (Provider - URL):

- Xiaowan: [https://cdn.nyat.icu/sakurairo_vision/@2.7/](https://cdn.nyat.icu/sakurairo_vision/@2.7/)
- Xiaoqi: [https://iro.yateam.cc/2.5/](https://iro.yateam.cc/2.5/)
- Xiaozhi: [https://api.kuroko.cn/sakurairo_vision/@2.7/](https://api.kuroko.cn/sakurairo_vision/@2.7/)
- Xiaozhi (Genshin Special Edition): [https://api.kuroko.cn/Sakurairo_Vision_Genshin/](https://api.kuroko.cn/Sakurairo_Vision_Genshin/)
- CircleCrop: [https://vision-public.aiccrop.com/@2.7/](https://aiccrop.com/2023/sakurairo-vision-public/)

If you use the **Genshin Special Edition**, go to `Homepage Options → Cover Social Section Options` and change the `Social Icon Style` to **Coral Vermilion**.

For theme versions **2.7 and above**, set the `Social Icon Style` to **Flat Colorful**.
:::

## Privacy Information

This theme respects your privacy.

However, if you use services provided by Chinese mainland service providers pre-configured in the theme, those providers may collect visitor data and statistics.  
You can reduce data sent to third parties by localizing theme resources — configuration options are provided in the theme.

**You can choose whether to enable "Send theme version info to Fuukei Official" here.**

::: tip
The theme only sends the time and version information to Fuukei Official.  
The data is regularly purged and used solely for version tracking and statistics.
:::
