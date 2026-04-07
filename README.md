# WP Rig Component Registry

This repository acts as the source of truth for the WP Rig Component Registry (OCR). The WP Rig Component Registry plugin on `wprig.io` communicates with this repository via the GitHub API to serve components to the WP Rig CLI.

## Directory Structure

The repository follows a simple directory-per-component structure. Each component is located in its own top-level folder:

```text
/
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

## Component Requirements

Each component directory must contain the following files:

- `Component.php`: The main PHP logic for the component.
- `manifest.json`: Metadata about the component (name, version, etc.).
- `SPEC.md`: Specification and usage instructions.
- `SKILL.md`: Documentation on how the component interacts with AI or specific skills it provides.

## Setup & Integration

For detailed instructions on how to set up this repository and integrate it with the WP Rig Registry plugin, see the [GitHub Setup Guide](docs/wprig-registry-github-setup.md).

## Contributing

To submit a new component:
1. Create a new directory for your component.
2. Add the required files (`Component.php`, `manifest.json`, `SPEC.md`, `SKILL.md`).
3. Open a Pull Request for review.

---
*Powered by [WP Rig](https://wprig.io)*
