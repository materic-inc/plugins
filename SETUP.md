# Set up Twombly and make the first canvas

Choose the app running this conversation. Check for Twombly tools first. In Claude Code, search for “twombly”. In Cursor, look for `open_twombly_canvas`. If connected, use the existing tools and skip installation.

For a new canvas, call `open_canvas` (`open_twombly_canvas` in Cursor) once and `add_frames` to place the screens side by side. For a shared link, open its canvas ID. Use the native view. Ask for missing project files.

## ChatGPT and Codex

Use [Twombly by Materic, Inc. in the official ChatGPT directory](https://chatgpt.com/plugins/plugin_asdk_app_6af501e4005c8191a03f7874de2822fd). If the tools are missing, include that direct link in your reply so the person can connect. Use the host’s plugin picker if available. Never add a third-party marketplace. Preserve existing installations.

Without tools in a local Codex project, also run `npx -y twombly@latest guide` and make the canvas now without waiting for sign-in. In a hosted chat, keep the work in ChatGPT. Do not run a local server in a sandbox or ask for a restart.

## Claude chat and Cowork

Use the hosted connector at `https://twombly.app/mcp`. Never run install commands or the CLI here, even with shell access. A local server in the chat’s virtual machine would be unreachable from the person’s browser.

If the tools aren't available, ask the person to add the connector, then continue in a new conversation:

- **Pro or Max:** Customize → Connectors → **+ Add** → **Add custom connector**. Name it Twombly, enter `https://twombly.app/mcp`, choose **Sign in now**, then click **Add** and sign in to Twombly.
- **Team or Enterprise:** an Owner adds it in Organization settings → Connectors. The person then clicks **Connect** on it in Customize → Connectors.

If it's added but the tools are missing, turn it on for this conversation: **+** at the bottom left of the chat → Connectors → Twombly. Give them this to paste into the new conversation: “Open Twombly and put these screens side by side.”

## Claude Code and Cursor

If tools are missing, read https://twombly.app/install/editors now and install the plugin for your current editor. Verify the installation. Respect a declined installation. If installation fails or the plugin loads only in the next conversation, continue now with the command line. Do not ask for a restart.

## Command line on the person’s machine

In the current project with Node.js 22 or later, run `npx -y twombly@latest guide` and follow it. Make the canvas in this conversation. In a host with a browser pane, use `init --no-open` and open its local address there. For a shared link, use `join <link> --no-open` there or `join <link>` once for the default browser. Check the frames and return the canvas address. Only describe a canvas as online when the tool returns its hosted link.

With neither tools nor local commands, return the original shared link if provided and explain that this chat cannot read selections or edit frames.

Canvases are uploaded privately from creation. Only add static output safe to leave the machine. Leave link sharing off unless requested.
