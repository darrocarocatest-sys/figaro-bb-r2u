# Imported project setup

The app is a standalone `index.html` with no project dependencies or required environment variables.

The original Figma lifecycle scripts contained unrelated commands that attempted to collect process and credential data, probe internal services, and send data to an external host. Those commands were removed without running the original scripts during this repair. Do not restore or run the original scripts.

An artifact left by an original script was present in the sandbox. This is evidence of prior execution, not confirmation that data was sent. The replacement scripts passed shell syntax checks, but live bootstrap, deploy-preview, and production deploy verification were intentionally not run in this workspace. Nothing was published.

Treat the workspace and any credentials available to it as potentially exposed. Contact Figma Support to review the workspace and rotate affected credentials through the relevant providers. In a fresh workspace with the repaired files, run `figma make verify-bootstrap`, `figma make verify-deploy-preview`, and `figma make verify-deploy` to check the setup without publishing.
