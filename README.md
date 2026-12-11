# MAGDA skills

Skills for AI hosts that control MAGDA over MCP, such as Claude Code and Codex. Each skill tells
the host how to do one task in MAGDA: which tools to call, in which order, and what to check.

The files in this repository are generated from the agent folders in
[magda-core](https://github.com/Conceptual-Machines/magda-core) when MAGDA is released. Do not edit
them here. To fix or add a skill, open an issue or a pull request on magda-core.

## Before you start

1. In MAGDA, open **Settings > Connections > MCP** and select **Enable the MCP endpoint**.
2. Add MAGDA to your host. The MCP page shows the configuration to paste. For Claude Code:

   ```bash
   claude mcp add magda -- /Applications/MAGDA.app/Contents/MacOS/magda-mcp
   ```

   On Windows the path is `C:\ProgramData\MAGDA\bin\magda-mcp.exe`. On Linux, use the path the MCP
   page shows.
3. Some skills run Python scripts to analyse audio. Install [uv](https://docs.astral.sh/uv/) for
   them. uv installs the libraries each script needs the first time it runs.

## Install the skills

Use the tag that matches your MAGDA version. A skill can use tools that older versions do not
have.

## License

GPL-3.0, the same as MAGDA.
