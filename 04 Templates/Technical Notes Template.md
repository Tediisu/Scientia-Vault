<%*
const title = await tp.system.prompt("Note title");
await tp.file.move("/01 Notes/" + title);
-%>
---
created: <% tp.date.now("YYYY-MM-DD") %>
tags: 
---
# <% title %>

<!-- The idea in your own words -->

## Example
<!-- code, command, equation, or tiny worked case -->

## Gotchas / when it breaks

## Links
- Related: 
- Source: