<%*
const title = await tp.system.prompt("Note title");
await tp.file.move("/01 Notes/" + title);
-%>
---
created: <% tp.date.now("YYYY-MM-DD") %>
tags: 
---
# <% title %>

<!-- The idea, in your own words, 3–8 sentences, keep it brief -->


## Links
- Related: 
- Source: