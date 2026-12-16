<%*
const title = await tp.system.prompt("Problem title");
await tp.file.move("/03 Problems/" + title);
-%>
---
created: <% tp.date.now("YYYY-MM-DD") %>
type: problem
tags: 
---
# <% title %>
<!-- e.g. "Segfault from returning pointer to local variable" 
     or "Block sliding down incline with friction" -->

## Problem

## Where I got stuck

## Solution / fix

## Concept it tested
- [[ ]]