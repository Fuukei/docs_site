---
title: Shortcodes
---

# Shortcodes <Badge type="warning" text="3.1 RC" />

Search for **Sakurairo** in the WordPress block inserter. The theme supplies 15 blocks for 18 shortcode names. The **Callout Block** toolbar lets you choose any of the four notice styles below.

You can also paste the examples into a WordPress **Shortcode** block or the classic editor. Existing 3.0.11 callouts, ShowCards and conversations remain editable. Use the block’s **Transform** menu if you want to switch an individual block to dynamic rendering.

Preview native blocks such as headings, tables, quotes and code in the editor and on the post page. A **Preformatted** block preserves the original spacing without adding the code highlighter.

## Alert Boxes

Wrap text in these tags to show styled alerts:

- **Prohibited**  
  ```markdown
  [noway]This is a “no way” alert[/noway]
  ```  
  ![](/short-code/noway.png)

- **Allowed**  
  ```markdown
  [buy]This is an “allowed” alert[/buy]
  ```  
  ![](/short-code/buy.png)

- **Task**  
  ```markdown
  [task]This is a task alert[/task]
  ```  
  ![](/short-code/task.png)

- **Warning**  
  ```markdown
  [warning]This is a warning alert[/warning]
  ```  
  ![](/short-code/warn.png)

## Collapsible Sections

Hide content behind a toggle:

```markdown
[collapse title="Click to expand"]Here is the hidden content[/collapse]
```

![](/short-code/collapse1.png)  
![](/short-code/collapse2.png)

## GitHub Repository Card

Use the owner and repository name or a full GitHub URL. The cache duration is in seconds. It defaults to six hours, with a minimum of five minutes. If GitHub is temporarily unavailable, the card can display the last saved result.

```text
[ghcard path="mirai-mamori/Sakurairo" cache="21600"]
[ghcard path="https://github.com/mirai-mamori/Sakurairo"]
```

![](/short-code/ghcard.png)

## Custom Info Card

Display a colored info card with icon, title, image, and link:

```markdown
[showcard icon="fa-regular fa-bookmark" title="Title"
  img="https://example.com/image.jpg" color="#cce1eb"]
https://example.com
[/showcard]
```

![](/short-code/showc.png)

## Chat Bubbles

Create left/right chat bubbles:

```markdown
[conversations avatar="https://example.com/avatar.jpg" direction="row"]
Hello
[/conversations]

[conversations avatar="https://example.com/avatar.jpg" direction="row-reverse"]
World
[/conversations]
```

![](/short-code/dis.png)

## Bilibili Video Embed

Use the full BV or av identifier. Separate multiple IDs with spaces.

```text
[vbilibili]BV1xx411c7mD[/vbilibili]
```

![](/short-code/bvcode.png)

## Steam Status Card

Requires Steam API setup as described in the [Steam Library Template Usage](/en/Sakurairo/Steam/).  
Use your Steam UID:

```markdown
[steamuser]YOUR_STEAM_UID[/steamuser]
```

Offline example:  
![steamuser](/short-code/offonline.png)  
Online example:  
![steamuser](/short-code/online.png)

## Checkboxes, labels and progress

```text
[checkbox inline="true" checked="true"]Check the preview[/checkbox]
[label color="warning" shape="round"]In review[/label]
[progressbar color="success" progress="42.5"]Translation[/progressbar]
```

Checkbox clicks are temporary. Labels support `info`, `warning` and `severe`. Progress values range from 0 to 100.

## Timeline

Use one event per line. Separate the date, title and optional description with `|`. In the Timeline block, enter only the rows and choose a vertical or horizontal layout in the sidebar.

```text
[timeline layout="vertical" accent="match"]
April|First draft
May|Review|Check the mobile layout
[/timeline]
```

## Hidden text, dates and literal examples

```text
[hidden type="blur" tip="Reveal answer"]The answer is 42.[/hidden]
[post_time format="Y-m-d"]
[post_modified_time format="Y-m-d H:i"]
[noshortcode][task]This example stays as text.[/task][/noshortcode]
```

Hidden text is a visual effect. Anyone can read it in the page HTML. The date blocks use the post’s publication and modification dates. Use **Literal shortcode** to display a shortcode without running it.
