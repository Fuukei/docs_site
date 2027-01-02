---
title: 关于主题
---

# 关于主题 <Badge type="tip" text="3.1" />

## 版本信息

![主题后台的版本标志和版本号](/about_theme/ver_info.png)

在这里可以查看版本标志、主题版本号和内部版本号。如果之前安装过 3.1 候选版，替换前后可能都显示 `3.1.0`。请核对安装包文件名。

## 更新相关

### 主题更新源

![](/about_theme/upgrade_source.png)

可以直接在 WordPress 后台检查并更新

- 如服务器在国内，访问 GitHub 不畅时，则可以更换其他更新源

- 使用官方源时可以选择更新通道

## 资源控制

[升级到 3.1](/first-step/upgrade-3-1/) 后，如果 CDN 尚未同步，可暂时开启下方两项本地资源开关。若仍加载旧样式或脚本，请清除页面缓存和浏览器缓存。视觉资源路径单独设置。

### 本地提供关键前端资源

默认开启。关键资源是指那些其加载性能将对用户体验产生重大影响的资源。

### 本地提供其他前端资源

主题文件夹中不太重要的前端资源。

### 从公共 CDN 提供第三方库

当禁用时，与主题脚本一起被构建打包的第三方依赖，将从与关键前端资源完全相同的来源加载。

### 公共 CDN 路径

![](/about_theme/public_cdn.png)

可选择 **WAFPRO** 或 **jsDelivr**。主题会在路径中加入完整版本号。例如，3.1.0 在 WAFPRO 上使用 `sakurairo/@3.1.0/`，其中包括 `style.css`、`css/` 和 `js/`。如果开启 PJAX 后站内跳转异常，请确认镜像已同步整个 `js/` 目录，包括按需加载的脚本。

### 视觉资源路径

视觉资源按系列版本存放。主题 3.1.0 默认使用 `https://s.nmxc.ltd/sakurairo_vision/@3.1/`。如果新版目录尚未就绪，可以暂时继续使用 `https://s.nmxc.ltd/sakurairo_vision/@3.0/`。

升级会迁移旧版官方默认值，保留自定义镜像和图片地址。使用自建镜像时，请先按 [Sakurairo Vision](https://github.com/Fuukei/Sakurairo_Vision) 的目录结构同步资源，再填写以 `/` 结尾的目录地址。

切换后检查首页社交图标、评论表情和后台背景。如果仍有图片未加载，请检查加载图、背景等单独保存的 URL。

::: tip 第三方视觉资源镜像

筱烷的 3.1 镜像为 `https://cdn.nyat.icu/sakurairo_vision/@3.1/`。

以下地址用于旧版或定制资源，切换前请确认所需文件齐全。

- 小七：[https://iro.yateam.cc/2.5/](https://iro.yateam.cc/2.5/)
- 小智：[https://api.kuroko.cn/sakurairo_vision/@2.7/](https://api.kuroko.cn/sakurairo_vision/@2.7/)
- 小智（原神特供版）：[https://api.kuroko.cn/Sakurairo_Vision_Genshin/](https://api.kuroko.cn/Sakurairo_Vision_Genshin/)
- CircleCrop：[https://vision-public.aiccrop.com/@2.7/](https://aiccrop.com/2023/sakurairo-vision-public/)

如使用 `原神特供版` 需要在 `主页设置 → 封面社交区域设置` 中，将 `社交网络图标` 更换为`珊瑚朱色` 

使用其他旧版镜像时，请检查所选图标样式是否存在于镜像的 `display_icon/` 目录中。
:::

## 隐私信息

主题尊重您的隐私

但是，当您使用主题预置的中国大陆服务商提供的服务时，服务商可能会收集有关您的访问者的数据并统计数据
您可以通过本地化与主题相关的资源来减少发送给第三方的信息，主题提供相关选项配置

**可以在此处设置是否开启“发送主题版本到 Fuukei 官方”**

::: tip
主题只会向 Fuukei 官方发送时间和版本信息，数据将定期清理并仅用于统计版本更新。
:::
