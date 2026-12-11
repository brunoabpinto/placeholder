---
title: "I Built a Markdown Editor for Myself"
slug: luca
publishDate: 11 Dec 2026
description: A quiet place to write, with plain files and no database.
---

I wanted a quiet place to write. Open a folder, pick a file, start typing.

So I built **Luca**, a minimal Markdown editor for Mac, Windows and Linux.

Repository: [github.com/brunoabpinto/luca](https://github.com/brunoabpinto/luca)

Website: [luca-editor.netlify.app](https://luca-editor.netlify.app/)

Download: [Releases](https://github.com/brunoabpinto/luca/releases)

## What I wanted

- Plain `.md` files in a normal folder
- A focus mode
- Autosave I can trust
- No database

That was the whole list.

## Focus mode

Press `⌘D` and everything fades except the paragraph you're writing. The sidebar disappears too.

As you type, the line you're on stays in the middle of the screen, so you're never stuck writing at the bottom edge.

## Your files stay yours

Luca doesn't import anything. You open a folder, and your documents stay where they are. Paste an image and it's saved right next to the document, as a normal file.

If you stop using Luca tomorrow, there's nothing to export.

## Saving safely

Plain files mean other apps can change them while you're writing. Autosave makes that worse, because the app could quietly overwrite something you never saw.

So on every save, Luca compares the file on disk with the last version it knew about. If they don't match, it leaves the file alone and puts your text in a copy next to it:

`Draft.md -> Draft (conflict).md`

You end up with two files to sort out, but you never lose a version.

Saving itself goes through a temporary file that then replaces the original. If the app crashes halfway, you still have the old version instead of half of a new one.

## The stack

Luca is built with [Tauri](https://tauri.app), so the interface is TypeScript and the file handling is Rust. [CodeMirror](https://codemirror.net) does the editing.

## Try it

Luca is free, and it always will be.

It isn't signed, so your system may complain the first time you open it. On a Mac, go to System Settings, then Privacy & Security, then Open Anyway. On Windows, choose More info, then Run anyway.

I built it for me, so I'll keep adding the features I need. If they happen to be the ones you need too, even better.
