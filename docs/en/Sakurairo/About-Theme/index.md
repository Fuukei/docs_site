---
title: About the Theme
---

# About the Theme <Badge type="tip" text="3.1" />

## Version Info

![Logo and version numbers in the theme dashboard](/about_theme/ver_info-en.png)

This panel shows the logo, theme version and internal version. If you installed a 3.1 release candidate, check the ZIP filename. Both builds may show `3.1.0`.

## Update Related

### Theme Update Source

![](/about_theme/upgrade_source.png)

You can check and update the theme directly from the WordPress dashboard.

- If your server is located in mainland China and has difficulty accessing GitHub, you can switch to an alternative update source.

- When using the official source, you can choose the update channel.

## Resource Control

If the CDN is missing files after you [upgrade to 3.1](/en/first-step/upgrade-3-1/), temporarily enable both local resource options below. If scripts or styles still look outdated, clear the page and browser caches. The visual resource base path is a separate setting.

### Provide Key Frontend Resources Locally

Enabled by default. Key resources refer to those whose loading performance significantly affects user experience.

### Provide Other Frontend Resources Locally

Less important frontend resources in the theme folder.

### Load Third-Party Libraries via Public CDN

If disabled, third-party dependencies bundled with the theme scripts will be loaded from the same source as the key frontend resources.

### Public CDN Path

![](/about_theme/public_cdn.png)

Choose **WAFPRO** or **jsDelivr**. The theme appends its full version to the path. For example, WAFPRO serves 3.1.0 from `sakurairo/@3.1.0/`, including `style.css`, `css/` and `js/`. If PJAX navigation fails, check that the mirror has the entire `js/` directory, including scripts loaded on demand.

### Visual Resource Path

Visual resources use the series version. Theme 3.1.0 defaults to `https://s.nmxc.ltd/sakurairo_vision/@3.1/`. If that directory is unavailable, you can temporarily use `https://s.nmxc.ltd/sakurairo_vision/@3.0/`.

An upgrade migrates older official defaults and keeps custom mirrors and image URLs. For a self-hosted mirror, copy the complete [Sakurairo Vision](https://github.com/Fuukei/Sakurairo_Vision) directory structure before entering the base URL with a trailing `/`.

After switching, check the social icons on your homepage, comment emoji and the dashboard background. If images are missing, check the separate URLs saved for loading indicators and backgrounds.

::: tip Third-party mirrors

Xiaowan’s 3.1 mirror is `https://cdn.nyat.icu/sakurairo_vision/@3.1/`.

These older or customized mirrors may have different files. Check that they include the assets you use before switching.

- Xiaoqi: [https://iro.yateam.cc/2.5/](https://iro.yateam.cc/2.5/)
- Xiaozhi: [https://api.kuroko.cn/sakurairo_vision/@2.7/](https://api.kuroko.cn/sakurairo_vision/@2.7/)
- Xiaozhi (Genshin Special Edition): [https://api.kuroko.cn/Sakurairo_Vision_Genshin/](https://api.kuroko.cn/Sakurairo_Vision_Genshin/)
- CircleCrop: [https://vision-public.aiccrop.com/@2.7/](https://aiccrop.com/2023/sakurairo-vision-public/)

If you use the **Genshin Special Edition**, go to `Homepage Options → Cover Social Section Options` and change the `Social Icon Style` to **Coral Vermilion**.

For other older mirrors, check that your chosen icon style exists in the mirror’s `display_icon/` directory.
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
