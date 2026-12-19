---
name: odyssey-workspace
description: Open Odyssey60 inside a supported chat, show an interactive table, browse boards or reports, or continue in the Odyssey web app. Use for requests to see or interact with an Odyssey screen, including "표 화면을 보여줘", "회고 열어줘", and "show my Odyssey tables here".
---

# Open an Odyssey workspace

1. When the user requests a screen, call `open_odyssey` once with the chosen target. Use `screen` for a collection or destination such as `home`, `tables`, `projects`, `reports`, `retrospective`, or `suggestions`. Use `itemType` and `itemUid` together for one item. For a board, keep the requested `sheetId` and `listId` if known. For a table, pass `viewId` if requested. Use `todo`, `memo`, `projects`, `reports` or `tables` to browse the corresponding list.
2. For an item named in prose, find its ID with `search` or an appropriate list first. If the name is ambiguous, ask which item or show the collection. Do not guess IDs or pass a URL.
3. Let the user interact with the result. Search, filters, sorting and switching between grid and board apply to the displayed page. Use `offset` for additional pages. A sheet preview shows placement and accessible references. Use the table tools for a requested permanent change. Keep the supplied HTTPS link available when embedding is disabled. The chat preview uses the connected account. Direct website links including `/embed/` paths use the web session. The two accounts may differ. Never ask for a password or pass credentials in a URL.
4. For a link alone use `get_app_link`. For a data question use read tools without opening a screen. If the host has an earlier tool list, use the supported read tools and provide the corresponding web link when available. Do not imply a widget appeared if the client returned text.
