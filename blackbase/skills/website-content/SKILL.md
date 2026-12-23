---
name: website-content
description: Read, draft, change and translate website content kept in Blackbase, such as posts and services. Use when the person wants website text written, updated, checked or translated in Blackbase.
---
# Website content in Blackbase

Each workspace is a separate business. If `workspaces_list` shows several, pass the id of the one the person means as `workspace` in every call, and ask when it is not clear. Never copy one workspace's content into another unless they ask.

Everything you write is a draft. You cannot publish or delete: the person does that in Blackbase. Say so when you finish.

## Before writing
1. `cms_types_list` gives the content types and their fields. Use only those fields.
2. For a new text, read two or three existing entries of that type (`cms_entries_list`, then `cms_entries_get`) and match their tone and length.
3. Never invent prices, dates, opening hours or claims. Ask, or leave the field empty and say so.

## A new draft
Show the text first unless the person asked you to save it directly. Then `cms_entries_create`, with an `idempotency_key`.

## Change an entry
`cms_entries_get`, then `cms_entries_update` with only the changed fields and its `lock_version` as `expected_version`. A field's new value replaces the whole field, so keep the parts that stay. On a conflict, read it again and check what changed before trying again.

## Translate
1. `cms_languages_list` shows the languages and the main one. `cms_translations_list` shows what is missing.
2. `cms_translations_get`, then `cms_translations_update` with its version (0 starts a new translation).
3. Keep names, links and formatting as they are.

If a writing tool is missing, say that writing is not switched on for this connection and that connecting again lets the person switch it on.

## Finish
List what you saved: title, type, language, and anything left empty.
