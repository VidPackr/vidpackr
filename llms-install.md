# Installing the VidPackr MCP server (for an agent)

VidPackr's MCP server is part of a Mac app. It is not an npm or pip package,
and it is not started with a command: the person installs the app and presses
one button.

1. Check the computer: macOS 14 or later on Apple Silicon. On anything else,
   stop and tell the person VidPackr does not run there.
2. Ask the person to make a free account at https://vidpackr.xyz, download
   the app, move it to Applications, open it and sign in.
3. Ask the person to open the MCP panel in VidPackr, choose **Connect agent**
   and press **Connect** next to this client. VidPackr writes the MCP entry
   into the client's configuration. Do not write that entry yourself: it
   carries a token file path that only the app knows.
4. Ask the person to start a new conversation, then call the `get_started`
   tool. It answers whether a project is open and what to read first.

The app must stay open while you work. If the tools do not answer, ask the
person to check that VidPackr is running and that the client shows as
connected in the MCP panel.
