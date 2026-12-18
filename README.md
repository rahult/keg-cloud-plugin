# Keg Cloud

Run a project's tests in a Linux workspace and open a private preview of the app. The plugin works with Claude and Cursor. It connects to a machine you already have through your Keg account.

## Install

- **Claude Code** — run `/plugin install keg-cloud --marketplace rahult/keg-cloud-plugin` and reload plugins.
- **Claude and Cowork** — download the [Claude ZIP](https://github.com/rahult/keg-cloud-plugin/releases/latest/download/keg-cloud-claude.zip). In Plugins, choose **Add → Upload plugin** and select the ZIP.
- **Cursor** — download the [Cursor ZIP](https://github.com/rahult/keg-cloud-plugin/releases/latest/download/keg-cloud-cursor.zip). If local plugins are allowed, extract it into a new `~/.cursor/plugins/local/keg-cloud/` folder and reload Cursor. Check that `.cursor-plugin/plugin.json` is directly inside that folder.

## Connect a machine

1. Open [Keg Cloud Connect](https://cloud.runkeg.com/connect) and sign in. Check that your machine is running and that you have enabled agent access.
2. Connect **Keg Cloud** in your plugin settings. Approve the OAuth sign-in for the same Keg account. The plugin uses `https://mcp.runkeg.com/mcp`.
3. Ask “Which Keg Cloud machines can I use? Show the current selection without starting a workspace.” If you have several machines, choose one by name.

## Try a project

- “Use my existing checkout workspace on Keg Cloud. Run its tests and explain the first failure. Leave the code unchanged.”
- “Start the app in checkout and open a private preview. Check that the home page responds.”
- “Clone this public Git repository into a new Keg Cloud workspace and tell me what test commands the project provides.” Include the repository's HTTPS URL.

The **connect-keg** skill checks machine access. **test-and-preview** follows a test run to completion and verifies the preview when you request one. A workspace is a project folder and its runtime on the selected machine. The plugin does not sync your editor's local files automatically.

## Access and troubleshooting

The plugin sends tool arguments to Keg Cloud. Tools can read and change files, run commands with network access, and return output to the conversation. Review requests before approving them. Keep credentials out of messages, repository URLs and test output.

If no machines appear, verify the account, machine state and agent permissions on [Connect](https://cloud.runkeg.com/connect). If the browser asks for preview access, approve that browser in your [machine's console](https://cloud.runkeg.com/instances). Keep the code in the browser and console. To turn off agent access, return to Connect.

## Privacy and support

Read the [privacy policy](https://mcp.runkeg.com/privacy), [tool guide](https://mcp.runkeg.com/tools) and [license](LICENSE). For connection issues, security reports or privacy requests, email [contact@runkeg.com](mailto:contact@runkeg.com). Leave tokens, pairing codes and private project files out of reports.
