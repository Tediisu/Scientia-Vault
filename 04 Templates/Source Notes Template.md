<%*
const title = await tp.system.prompt("Source title");
await tp.file.move("/02 Sources/" + title);
-%>
---
created: <% tp.date.now("YYYY-MM-DD") %>
type: source
author: 
---
# <% title %>

## Key points (my words)
- 

## Notes created from this
-