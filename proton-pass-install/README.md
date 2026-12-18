# Install Proton Pass CLI Action

This composite action installs the Proton Pass CLI (`pass-cli`) on the current GitHub Actions runner.

## Inputs

- `force-install` (optional, default: `false`): installs `pass-cli` even when it is already present in `PATH`.

## Outputs

- `pass-cli-version`: the installed `pass-cli` version string.

## Usage

```yaml
- name: Install pass-cli
  uses: peinser/actions/proton-pass-install@v1

- name: Check version
  run: pass-cli --version
```

## Notes

- When `pass-cli` is already in `PATH` (for example on our self-hosted runner image), nothing is installed.
- Otherwise it runs Proton's official installer script (`https://proton.me/download/pass-cli/install.sh`), which verifies the download's SHA256, into a per-job directory under `RUNNER_TEMP` that is added to `PATH`.
- Use this action before `proton-pass-secret` when a workflow needs to resolve Proton Pass secrets.
