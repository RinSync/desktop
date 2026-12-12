# Build Tauri shell

Status: draft / 0.1.0

Share web UI; disable arbitrary navigation and remote IPC. Expose minimal native commands; credentials in OS keychain. Signed updates, explicit camera/microphone permissions. Windows, macOS and Linux targets.

## Acceptance criteria

- Component follows the versioned protocol and fails closed on unsupported versions.
- Unit and integration tests cover invalid inputs and authorization failures.
- Cross-instance behavior is verified with independent authorities before claiming compatibility.
- No secrets in Git; document known limitations and deployment requirements.
