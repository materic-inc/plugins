---
name: twombly
description: Put screens, flows and design versions side by side on a shared canvas, with live controls to tune them. Use when asked to "put this on Twombly", "put these on a canvas", "lay out these versions", "show me all the variations side by side", or to see the screens or steps of a flow side by side; to keep or change values someone tuned on a canvas (sliders, colours, spacing); or to share explorations with real-time cursors and comments. Works with any framework in any repo.
---

Use existing Twombly tools. For setup or missing tools, follow https://twombly.app/install for the current app. Claude chat and Cowork use only the hosted connector.

When the Twombly tools take a canvas ID and frame files, use these hosted tools. If the person gives you a Twombly link, open the canvas with the ID from the link. For a new canvas, call `open_canvas` (named `open_twombly_canvas` in the Cursor plugin) once and keep its ID for the conversation. For a canvas shared with the person, use `list_canvases` first. Find the match by owner and title in `shared`, ask if ambiguous, then open its ID. Never create a substitute.

When the owner asks to invite a person, use `invite_to_canvas` with the canvas ID, their email and role (`viewer` or `editor`). Ask for missing details. This can change their current role. Only use `share_canvas` for explicit public link sharing or to revoke all access.

For files already on disk, especially images, fonts or large SVGs, call `prepare_upload` and follow its transfer instructions. Send the built folder directly from disk if your shell can reach the upload endpoint. Pass the resulting `bundle` to `add_frames` or `update_frame`. Reuse it for variants in the same build by giving each frame its own `entry`. Use inline `files` for small frames you write in the call.

Include an entry HTML file and every asset it references. Use distinct titles and the actual design dimensions. Put related frames in the same call. Use files the person supplied or asked you to create. Ask for missing source material when you cannot access it.

Use `list_frames` to find an existing frame's ID. Use `update_frame` to replace its files in place so comments and position survive. Use `get_comments` to read feedback. When the person sends a comment or selects a frame in chat, use that context to identify what they mean.
