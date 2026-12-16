Ctrl + N for a new note
Alt + T to use a template
Ctrl + Alt + T to use templater (this transfers the file to another folder base on its template)
Alt + M to move a file to another folder

This is a guide on writing/making notes for this project
**1. Folders** 
	`Inbox/ ← quick captures, unprocessed`
	`Notes/ ← permanent notes (one idea each)`
	`Sources/ ← literature notes (books, articles, lectures)`
	`Templates/ ← worked exercises, bugs you fixed, proofs you struggled with`
	`Pictures/ ← storing pictures`
	`Excalidraw/ ← storing drawings for visualization`
	
Don't make topic folders. Links and tags do the organizing, this is a zettelkasten after all.

**2. One rule: one idea per note**
Each permanent note answers a single idea, written in your own words. Title it as a statement, not a topic:

What a "statement title" looks like per subject

**C / C++**
- ✅ `Arrays decay to pointers when passed to functions`
- ✅ `RAII ties resource lifetime to object scope`
- ✅ `Undefined behavior lets the compiler assume it never happens`

**Linux**
- ✅ `Everything in Linux is a file, including devices`
- ✅ `File permissions are checked as owner, then group, then others`
- ✅ `Pipes connect stdout of one process to stdin of another`

**Math**
- ✅ `The derivative is the slope of the tangent line`
- ✅ `Eigenvectors keep their direction under a linear transformation`

**Physics**
- ✅ `Energy conservation lets you skip solving for forces`
- ✅ `Acceleration is always toward the center in uniform circular motion`

**3. A simple template**  
Enable _Settings → Core plugins → Templates_, set a template folder, and save this:
```markdown
---
created: {{date}}
tags: 
---
# {{title}}

<!-- The idea, in your own words, 3–8 sentences, keep it brief -->


## Links
- Related: 
- Source:
```

For source notes:
```markdown
---
created: {{date}}
type: source
author: 
---
# {{title}}

## Key points (my words)
- 

## Notes created from this
-
```

For technical notes like coding or math etc...:
```markdown
---
created: {{date}}
tags: 
---
# {{title}}

<!-- The idea in your own words -->

## Example
<!-- code, command, equation, or tiny worked case -->

## Gotchas / when it breaks

## Links
- Related: 
- Source:
```

Problem note template:
```markdown
---
created: {{date}}
type: problem
tags: 
---
# {{title}}
<!-- e.g. "Segfault from returning pointer to local variable" 
     or "Block sliding down incline with friction" -->

## Problem

## Where I got stuck

## Solution / fix

## Concept it tested
- [[ ]]
```

The **"Where I got stuck"** section is the most valuable part of this note. It's what you review before exams.

**4. Linking is the whole point**
When writing a note, ask: _what does this connect to?_ Then type `[[` and link it. Even one link per note is enough. In the Links section, say _why_ it connects: `[[Indexes speed up reads]]: same tradeoff idea`.

**5. Hub notes instead of folders**  
When ~5+ notes cluster around a theme, make one "map" note that just lists them:

**MOCs per subject**
```markdown
# C Programming MOC
## Memory
- [[Stack variables die when the function returns]]
- [[malloc memory lives until you free it]]
## Pointers
- [[Arrays decay to pointers when passed to functions]]
- [[Pointer arithmetic scales by type size]]
## Problems
- [[Segfault from returning pointer to local variable]]
```

Cross-subject links are a bonus. For example, `[[Stack variables die when the function returns]]` connects to the Linux note `[[Each process has its own virtual address space]]`.

**MOC** = **Map of Content**. It's a regular note whose only job is to point to other notes on a theme, like a table of contents you build yourself.

**Why not just use folders?**

- A note can only live in **one folder**, but it can appear in **many MOCs**. `Caching trades memory for speed` fits under both _Databases_ and _Web Performance_.
- Folders just store notes. A MOC lets you **order and group** them, and add a line on why each one matters.
- Clicking a MOC link takes you straight into the idea, and backlinks take you back out.

**When to make one**  
Don't plan them upfront. Make one when you notice:

- You keep linking the same few notes together, or
- You search for a topic and find ~5+ scattered notes.

**A better MOC than a plain list**  
Group the notes and add short context:
```markdown
---
tags: moc
---
# Databases MOC

## Performance
- [[Indexes speed up reads]]: but slow down writes
- [[Caching trades memory for speed]]

## Design
- [[Normalization reduces redundancy]]
- [[Denormalization trades redundancy for read speed]]: counterpoint to above

## Open questions
- When is a NoSQL store actually better? (no note yet)
```

The "Open questions" section is useful because it shows gaps you could write notes about.

**Link back from the notes**  
In each note's Links section, add `MOC: [[Databases MOC]]` so you can always jump up a level.

**Nesting**  
MOCs can list other MOCs. Once you have several, make a top-level `Home` note:
```markdown
# Home
- [[Databases MOC]]
- [[Networking MOC]]
- [[Capstone MOC]]
```

You can pin it or set it as your startup note, and it becomes your vault's front door.

**Tips**

- Keep them in `10 Notes/` with everything else. The `moc` tag (or the "MOC" in the title) is enough to find them.
- Expect them to change. Split one when it gets past ~20–30 links, such as `Databases MOC` → `Database Performance MOC`.
- Use Ctrl+O and type "MOC" to quickly jump between them.

**6. The workflow**

1. Capture anything into `Inbox` (messy is fine).
2. Once a day or week, process the inbox. Rewrite each worthwhile idea as a permanent note, link it, and delete or archive the capture.
3. Use Graph view or Backlinks occasionally to spot connections.

**Workflow for studying**
1. **During lecture or reading:** dump rough notes into `Inbox` or a Source note.
2. **After:** pull out 2–5 concepts and write each as a permanent note with an example.
3. **When doing exercises or labs:** log anything you got wrong or stuck on in `30 Problems/`, and link it to the concept it tested.
4. **Before exams:** open the subject MOC, then reread your Problem notes.

**Rules that matter most for technical subjects**
- **Write it so you could teach it.** If you can't explain it in your own words, you don't understand it yet. The note exposes that.
- **Always include a minimal example.** A concept without a code snippet, command, or number is easy to forget.
- **Don't copy docs or textbooks.** Link to the man page or chapter in `Source:`, and write only what you understood.
- **Linux tip:** for commands you use often, make one cheat-sheet note per tool, such as `grep cheat sheet`. That's fine even though it breaks the one-idea rule, since it's reference material, not a concept.


**Optional settings worth toggling**

- _Files & Links → Default location for new notes_ → `00 Inbox`
- _Files & Links → Use [[Wikilinks]]_ → on
