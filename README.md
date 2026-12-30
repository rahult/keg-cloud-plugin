# Keg Cloud

Build an app from an idea, run a project's tests in a Linux workspace and open a private preview of the app. The plugin works with Claude and Cursor. It connects to a machine you already have through your Keg account.

## What Keg Cloud can do on your behalf

Your account permissions and the machine’s settings determine which actions are available. Review the target, command and destination before you approve a request.

- **Read and change projects.** Select a machine, connect to a workspace, read or overwrite files, inspect service logs and telemetry, run evaluations, and start or stop commands. Some operations create a default workspace if it is missing.
- **Send data.** The plugin sends tool arguments to Keg Cloud and returns results to your app. Git tools can clone, commit, pull and push code to a configured remote. Commands have network access and can send files and other data to third parties.
- **Publish and change access.** Open or close previews and request public access. A public preview requires owner approval. Closing a preview revokes browser access. Release proposals and rollbacks can publish changes immediately under automatic deployment policy. Other policies require approval.
- **Delete data.** Commands can delete files. Removing a workspace or dependency permanently deletes its stored data. Stopping a workspace preserves its files.
- **Run locally.** On a paired computer, the owner can confirm a short program in the terminal. It runs in a disposable sandbox with network access and no mounted folders.

There are no payment or subscription tools. The plugin cannot pay for a plan or grant account membership.

## Install

- **Claude Code** — run `/plugin install keg-cloud --marketplace rahult/keg-cloud-plugin` and reload plugins.
- **Claude and Cowork** — download the [Claude ZIP](https://github.com/rahult/keg-cloud-plugin/releases/latest/download/keg-cloud-claude.zip). In Plugins, choose **Add → Upload plugin** and select the ZIP.
- **Cursor** — download the [Cursor ZIP](https://github.com/rahult/keg-cloud-plugin/releases/latest/download/keg-cloud-cursor.zip). If local plugins are allowed, extract it into a new `~/.cursor/plugins/local/keg-cloud/` folder and reload Cursor. Check that `.cursor-plugin/plugin.json` is directly inside that folder.

## Connect a machine

1. Open [Keg Cloud Connect](https://cloud.runkeg.com/connect) and sign in. Check that your machine is running and that you have enabled agent access.
2. Connect **Keg Cloud** in your plugin settings. Approve the OAuth sign-in for the same Keg account. The plugin uses `https://mcp.runkeg.com/mcp`.
3. Ask “Which Keg Cloud machines can I use? Show the current selection without starting a workspace.” If you have several machines, choose one by name.

## Try a project

- “Keg build me a tip calculator I can try on my phone.”
- “Use my existing checkout workspace on Keg Cloud. Run its tests and explain the first failure. Leave the code unchanged.”
- “Start the app in checkout and open a private preview. Check that the home page responds.”
- “Clone this public Git repository into a new Keg Cloud workspace and tell me what test commands the project provides.” Include the repository's HTTPS URL.

The **connect-keg** skill checks machine access. **build-with-keg** writes, tests, previews and releases an app in the chat. **test-and-preview** follows a test run to completion and verifies the preview when you request one. The plugin has the same version as Keg. A workspace is a project folder and its runtime on the selected machine. The plugin does not sync your editor's local files automatically.

## Access and troubleshooting

Keep credentials out of messages, repository URLs and test output.

If no machines appear, verify the account, machine state and agent permissions on [Connect](https://cloud.runkeg.com/connect). If the browser asks for preview access, approve that browser in your [machine's console](https://cloud.runkeg.com/instances). Keep the code in the browser and console. To turn off agent access, return to Connect.

## Privacy and support

Read the [privacy policy](https://mcp.runkeg.com/privacy), [tool guide](https://mcp.runkeg.com/tools) and [license](LICENSE). For connection issues, security reports or privacy requests, email [contact@runkeg.com](mailto:contact@runkeg.com). Leave tokens, pairing codes and private project files out of reports.
