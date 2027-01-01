---
title: 短代码
---

# 短代码 <Badge type="warning" text="3.1 RC" />

在 WordPress 区块插入器中搜索 **Sakurairo**。主题提供 15 个区块，对应 18 个短代码名称。选中**提示块**后，可通过工具栏切换下方四种提示类型。

也可以将示例粘贴到 WordPress 的**短代码**区块或经典编辑器。3.0.11 中的提示块、卡片信息块和聊天气泡可继续编辑。需要切换到动态渲染时，使用区块工具栏的**转换**菜单逐个转换。

标题、表格、引用和代码等原生区块可在编辑器与文章页中对照预览。如需保留空格和换行，可使用**预格式化文本**区块，主题不会为其添加代码高亮工具栏。

## 提示块

### 禁止提示块

```
[noway]这是禁止提示块[/noway]
```

![](/short-code/noway.png)

### 允许提示块

```
[buy]这是允许提示块[/buy]
```

![](/short-code/buy.png)

### 任务提示块

```
[task]这是任务提示块[/task]
```

![](/short-code/task.png)

### 警告提示块

```
[warning]这是警告提示块[/warning]
```

![](/short-code/warn.png)

## 折叠信息块

```
[collapse title="这是收缩信息块，这里是标题"]这里是信息[/collapse]
```

![](/short-code/collapse1.png)
![](/short-code/collapse2.png)

## GitHub 仓库信息块

可填写“所有者/仓库名”或完整的 GitHub 网址。缓存时间以秒为单位，默认六小时，最短五分钟。GitHub 暂时无法访问时，若有上次成功获取的数据，卡片会使用该数据。

```text
[ghcard path="mirai-mamori/Sakurairo" cache="21600"]
[ghcard path="https://github.com/mirai-mamori/Sakurairo"]
```

![](/short-code/ghcard.png)

## 卡片信息块

```
#icon# 替换为 FontAwesome 6 icon
#标题# 替换为卡片标题
#图片链接# 替换为图片 URL
#链接# 替换为超链接
[showcard icon="#icon#" title="#标题#" img="#图片链接#" color="#cce1eb"]#链接#[/showcard]

例如：
[showcard icon="fa-regular fa-bookmark" title="mirai-mamori" img="https://s.nmxc.ltd/sakurairo_vision/asuhe/avatar.jpg" color="#cce1eb"]https://kiseki.blog[/showcard]
```

![](/short-code/showc.png)

## 聊天气泡

```
将 #头像# 替换为头像 URL、 #文本# 替换为聊天文本
#对齐方式# 为 row 时聊天气泡靠左，为 row-reverse 时聊天气泡靠右
[conversations avatar="#头像#" direction="#对齐方式#"]#文本#[/conversations]

例如：
[conversations avatar="https://s.nmxc.ltd/sakurairo_vision/asuhe/avatar.jpg" direction="row"]Hello[/conversations]
[conversations avatar="https://s.nmxc.ltd/sakurairo_vision/asuhe/avatar.jpg" direction="row-reverse"]World[/conversations]
```

![](/short-code/dis.png)

## bilibili视频

使用完整的 BV 号或 av 号。多个视频 ID 用空格分隔。

```text
[vbilibili]BV1xx411c7mD[/vbilibili]
```

![vbilibili](/short-code/bvcode.png)

## steam状态卡片

要使用此功能，你需要先按照[Steam库模版使用说明](/Sakurairo/Steam/)配置好你的apiKey  
uid获取方法参考steam模版说明  

```
[steamuser]你的steamUID[/steamuser]  

```

![steamuser](/short-code/offonline.png)  
![steamuser](/short-code/online.png)

## 复选框、标签和进度条

```text
[checkbox inline="true" checked="true"]检查预览[/checkbox]
[label color="warning" shape="round"]审核中[/label]
[progressbar color="success" progress="42.5"]翻译进度[/progressbar]
```

复选框只临时响应访客点击。标签支持 `info`、`warning` 和 `severe` 三种颜色。进度值的范围是 0 到 100。

## 时间轴

每行填写一条记录，用 `|` 分隔日期、标题和可选的说明。使用时间轴区块时只需填写记录，在侧栏选择横向或纵向布局。

```text
[timeline layout="vertical" accent="match"]
四月|初稿
五月|审核|检查移动端布局
[/timeline]
```

## 隐藏文字、日期和短代码原文

```text
[hidden type="blur" tip="查看答案"]答案是 42。[/hidden]
[post_time format="Y-m-d"]
[post_modified_time format="Y-m-d H:i"]
[noshortcode][task]这段示例保留为原文。[/task][/noshortcode]
```

隐藏文字只有视觉遮盖效果，任何人都能在网页源代码中读到原文。日期区块分别显示文章的发布时间和修改时间。想展示短代码而不执行时，可使用**短代码原文**区块。
