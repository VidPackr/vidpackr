# VidPackr MCP server

VidPackr is a video editor for Mac with an MCP server inside. An agent such as
Claude Code or Codex edits the same timeline you see in the editor: it places
media, cuts by transcript, adds captions, mixes sound and exports. Each edit
records who made it, and an agent's edit is undone with ⌘Z like your own.

This repository holds the server's public metadata for MCP catalogs. The
editor's source code is not here; the app is at https://vidpackr.xyz.

## Requirements

- macOS 14 or later on Apple Silicon.
- The VidPackr app, open while the agent works.
- An MCP client: Claude Code, Codex, Antigravity, Grok Build or Cursor. With a
  ChatGPT subscription, work through Codex.

## Install

1. Make a free account at https://vidpackr.xyz and download the app
   (`https://dl.vidpackr.xyz/mac/VidPackr-latest-arm64.dmg`).
2. Open the DMG, move VidPackr to Applications and sign in.
3. In VidPackr open the MCP panel, choose **Connect agent** and press
   **Connect** next to your client. VidPackr writes the client's MCP
   configuration itself.
4. Start a new conversation in the client and describe the video.

## How it connects

The server runs inside the app and listens on this Mac only
(`http://127.0.0.1:7332/mcp`, Streamable HTTP, bearer token). **Connect**
registers a small stdio bridge in the client's configuration, so nothing is
copied by hand and no port is opened to the network. The agent runs on your
own subscription with its vendor.

## Privacy

Projects and media stay on your Mac, and speech recognition runs locally.
Privacy policy: https://vidpackr.xyz/privacy/

## Support

support@vidpackr.xyz · https://t.me/VidPackr_bot
