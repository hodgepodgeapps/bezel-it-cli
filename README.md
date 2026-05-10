# bezel-it-cli

CLI for [Bezel It - Frame Screenshots](https://apps.apple.com/us/app/bezel-it-frame-screenshots/id6444053674)

Bezel It is an app that lets you put device bezels around images and videos taken on Apple devices.

## Requirements

- **macOS**: macOS Tahoe (macOS 26.0) or later
- **Bezel It**: Version 2.5 or later

## Installation

First, download **Bezel It** (https://apps.apple.com/us/app/bezel-it-frame-screenshots/id6444053674) from the Mac App Store.

### Setting up the LaunchAgent

#### Method 1: Manual Setup

1. Open the **Bezel It** app and navigate to **Settings → Developer Mode**.
2. In the **Agent Status** section, press **Register**.

   ![Registering for Agent Part 1](pics/RegisteringForAgentPt1.png)

3. Press the **refresh** button on the left.
4. The status will change to **"Needs Approval"**. Press the **Approve** button.

   ![Registering for Agent Part 2](pics/RegisteringForAgentPt2.png)

5. Open **System Settings → General → Login Items** and enable **Bezel It** so the agent can run in the background.

   ![Registering for Agent Part 3](pics/RegisteringForAgentPt3.png)

#### Method 2: Quick Setup via App

1. Open **Bezel It** and load any image.
2. A button will appear in the **bottom-left** corner of the window.
3. Click it to view step-by-step instructions for setting up the CLI.

   ![Register Shortcut](pics/RegisterShortcut.png)

### Installing the CLI

Once the LaunchAgent is set up, install the CLI via Homebrew:

```bash
brew install hodgepodgeapps/tap/bezel-it
```

That's it — you're all set to run the CLI!

## Agent Skills

You can also use Bezel It with AI agents. Check out the [bezel-it-cli-skills](https://github.com/hodgepodgeapps/bezel-it-cli-skills) repository for available agent skills.
