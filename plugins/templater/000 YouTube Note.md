---
<%* 
const modalForm = app.plugins.plugins.modalforms.api;
const result = await modalForm.openForm("youtube-form");
await tp.file.rename(`YouTube - ${result.getValue("title")}`);
-%> 
tags:
  - "#untagged"
  - "#youtube-video"
created: <% tp.date.now("YYYY-MM-DD") %>
alias: 
---

# Content

# Reference
<%*
	tR += `- [${result.getValue("channel-name")}](${result.getValue("video-link")})`
-%>