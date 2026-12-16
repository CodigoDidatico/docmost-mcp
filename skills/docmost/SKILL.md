---
name: docmost
description: Read, search, write and review Opraite's Docmost (docs.opraite.pt) with the docmost MCP server (CodigoDidatico/docmost-mcp): research recipe, safe edits, comments, page placement.
---

# Docmost (docs.opraite.pt)

Server: Docmost 0.98.1, Community edition. MCP: `CodigoDidatico/docmost-mcp`. It signs in as a real account: every edit shows under that account in page history. Never print credentials or tokens.

## Spaces
Always search all three: Product Team `PT`, Development Team `DT`, AI Team `AI`.

## Research
1. `find_pages` per space (`spaceId`), not workspace-wide only; 2-3 query variants (EN + PT terms).
2. `get_page` each hit (`outline` first on long pages); record title, URL, `updatedAt`.
3. `list_comments` (`includeResolved` when history matters). Open threads = open questions; cite them.
4. Claim looks stale: `list_page_history`, then `get_page` with `historyId` to see who changed what.
5. Cross-check Linear and repo `docs/` when relevant. Report each source with its date.

## Writing
- Content in EN, concise. Never repeat the title as a leading `#` heading.
- Always `get_page` first and edit that; never rewrite from memory.
- Small change: `replace_page_text` with text copied exactly from `get_page` (merges live with open editors).
- One section: `update_page` with `heading` (replace, append, prepend, delete).
- Whole body: `update_page` replace with `expectedUpdatedAt` from the read. Refused on pages holding comments, diagrams or embeds: edit by section instead.
- New page: `create_page` with `parentPageId`; order with `beforePageId` / `afterPageId`. Verify with `list_pages` (`depth` for the tree).
- Images and files: `upload_attachment`, then place the returned Markdown.
- Comments: page-level, inline with `quote`, or a reply with `parentCommentId`. Resolve with `update_comment` `resolved`.
- Mentions: `@[Full Name]` in comments and page bodies mentions and notifies a member; `get_page` shows existing mentions the same way, so writing a body back keeps them.
- After a live edit `updatedAt` is null: Docmost saves within ~45 s; a history revision appears 1-5 min later.
- The sidebar does not refresh for API changes: reload the browser to see new or moved pages.
- After publishing: re-read every touched page and compare with the source; report differences.
- Ask the user before `delete_page` (moves to trash), `delete_comment` or `delete_attachment` (permanent), moving pages between spaces, or space edits.

## Not available (Community)
No official `/mcp` endpoint, page verification, templates, bases, or DOCX/PDF import and export. No notifications tool. Do not promise them.
