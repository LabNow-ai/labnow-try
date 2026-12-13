# LabNow Codespaces Environment Templates

This repository provides six Dev Container configurations that users can select when creating a GitHub Codespace:

| LabNow environment | Dev Container configuration | Container image |
| --- | --- | --- |
| LabNow Developer Essential | `.devcontainer/developer/devcontainer.json` | `labnow/labnow-open-dev:latest` |
| LabNow Data Science | `.devcontainer/data-science/devcontainer.json` | `labnow/labnow-open-data-science:latest` |
| LabNow Obsidian | `.devcontainer/obsidian/devcontainer.json` | `labnow/labnow-open-ignis:latest` |
| LabNow Hermes | `.devcontainer/hermes/devcontainer.json` | `labnow/labnow-open-hermes:latest` |
| LabNow OpenClaw | `.devcontainer/openclaw/devcontainer.json` | `labnow/labnow-open-ignis:latest` |
| LabNow GUI Linux | `.devcontainer/gui-linux/devcontainer.json` | `labnow/labnow-open-gui:latest` |

Each configuration preserves the image's default command, forwards port `80` as **LabNow Server**, and sets the forwarded port visibility to private. The Data Science configuration also installs the `REditorSupport.r` VS Code extension. Obsidian and Openclaw currently use the same container image.

The LabNow backend can map a user's environment choice to one of these fixed configuration paths and pass it as `devcontainer_path` when creating a Codespace. Keep this mapping on the backend rather than accepting arbitrary configuration paths from clients.

A Dev Container configuration is selected at creation time; changing `devcontainer_path` does not switch an existing Codespace to a different environment. To change environments, create a new Codespace with the desired configuration and manage both Codespaces' lifecycle and data in the product.
