---
title: Article Annotations
---

# Article Annotations <Badge type="warning" text="3.1 RC" />

You can access this page from `Dashboard → Posts → Article Annotations Management`.

## System Info

This section displays basic configuration info for the GPT API.

## Basic Usage

Choose a published post or page. **Generate Annotations** sends its text to the configured AI service. Successful generation replaces the current annotations, including manual edits. **Delete Annotations** removes the set.

For manual annotations, select an article without annotations and click **Create empty data**. Replace the example term in the editor. Using this action on an annotated post will replace its existing set.

## Long articles and recovery

Sakurairo splits long input at paragraph boundaries and sends the segments in parallel. **Other Options → ChatGPT Options → ChatGPT Max Tokens** controls input size. The default value is `7000`. For annotations the theme measures input in bytes, so a multilingual article may need more segments.

Each response can contain up to 4,096 output tokens. If the service reports that it reached its output limit, the theme tries once more by splitting that segment into two smaller requests. These extra requests may count toward your provider’s usage.

The theme saves a new set only after all segments succeed. If generation fails, the original annotations remain available. Check the endpoint and model settings before trying again. If the service has a lower output limit, a developer can lower the ceiling using the `sakurairo_annotation_output_token_limit` filter.

## Edit Annotations

After generating or creating empty annotations, the article will appear in the "Articles with Annotations" section.

![](/ai_annotations/annotations.png)  
Click "View Annotations" to display the current article’s annotation details. All content is editable.

- **Term**: A keyword in the article to be annotated.
- **Explanation**: The annotation or explanation of the keyword.
- Click **Add Annotation** to add a new entry.
- Click **Delete** next to an entry to remove it.
- Click **Save** to store your edits.

![](/ai_annotations/anno-demo.png)  
On the article page, annotated keywords will appear with superscript markers. Clicking the marker will display the annotation content.
