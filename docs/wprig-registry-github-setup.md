# GitHub Setup Guide: WP Rig Component Registry Repository

## Overview
This document provides instructions for setting up the GitHub repository that will act as the source of truth for the WP Rig Component Registry (OCR). The WP Rig Component Registry plugin on `wprig.io` will communicate with this repository via the GitHub API.

## 1. Repository Creation
1. **Name**: `wprig-components` (or any name you prefer).
2. **Visibility**: Public (so the registry can read manifests without complex auth for every user).
3. **Initialize**: Create with a `README.md` and a `.gitignore`.

## 2. Directory Structure
The repository should follow a simple directory-per-component structure. Each component should be located in its own top-level folder:

```text
/wprig-components
  ├── HeroSection/
  │   ├── Component.php
  │   ├── manifest.json
  │   ├── SPEC.md
  │   └── SKILL.md
  ├── ContactForm/
  │   ├── Component.php
  │   ├── manifest.json
  │   ├── SPEC.md
  │   └── SKILL.md
  └── README.md
```

## 3. GitHub Personal Access Token (PAT)
The `WP Rig Component Registry` plugin requires a PAT to perform write operations (like `rig:submit`).

1. Go to **GitHub Settings > Developer settings > Personal access tokens > Tokens (classic)**.
2. Click **Generate new token (classic)**.
3. **Note**: `WP Rig Registry API`.
4. **Scopes**:
   - `public_repo` (if repository is public) or `repo` (if repository is private).
5. **Generate Token** and save it. You will need to enter this in the plugin's admin settings page.

## 4. Automation & Verification (Optional)
To ensure all submitted components meet the WP Rig standards, you can add a GitHub Action:

1. Create `.github/workflows/validate-components.yml`.
2. Use a script (similar to `rig:test-component`) that runs on every pull request to verify that `manifest.json` is valid and all required files are present.

## 5. Integrating with the Plugin
Once the repository and token are ready:
1. Go to your WordPress admin (on `wprig.io`).
2. Navigate to **WP Rig Registry > Settings**.
3. Enter the **Repository Owner** (e.g., `wprig`), **Repository Name** (`wprig-components`), and the **Personal Access Token**.
4. Click **Test Connection**.

The registry will now be able to serve components to the WP Rig CLI.
