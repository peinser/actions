# Get Proton Pass Secret Action

This composite action logs in to Proton Pass with a Personal Access Token (PAT) and resolves one secret into a GitHub Actions output.

## What this action does

1. Uses `PROTON_PASS_PERSONAL_ACCESS_TOKEN` to authenticate via `pass-cli login`.
2. Resolves either:
   - a provided `pass://...` secret reference via `pass-cli run`, or
   - an item field via `pass-cli item view --share-id` + (`--item-id` or `--item-title`).
3. Writes the value to a file readable only by the runner user (`file` output), and exposes it base64-encoded as the `secret` output.
4. Masks the value in workflow logs: the encoded value, and the raw value (line by line for multi-line values).
5. Optionally logs out (`logout: true` by default), also when the step fails.

## Inputs

- `personal-access-token` (required): Proton Pass PAT string.
- `secret-reference` (optional): secret reference in `pass://vault/item/field` format.
- `vault-share-id` (optional): vault Share ID when you do not pass `secret-reference`.
- `item-id` (optional): item ID used with `vault-share-id`.
- `item-title` (optional): item title used with `vault-share-id`.
- `field` (optional, default: `note`): field name to extract from the item JSON. See [Supported fields](#supported-fields).
- `logout` (optional, default: `true`): whether to run `pass-cli logout` when done.

Input rules:

- Either `secret-reference` OR `vault-share-id` must be provided.
- When using `vault-share-id`, provide exactly one of `item-id` or `item-title`.

## Supported fields

The `field` input maps to a jq path on the `pass-cli item view --output json` response. Currently supported:

| Field  | jq path                  | Typical item type |
|--------|--------------------------|-------------------|
| `note` | `.item.content.note`     | Secure note       |

Unsupported field values cause the action to fail with an explicit error. To add a new field type, add a `case` branch in the action script with the corresponding jq path.

## Outputs

- `file`: path to a file holding the resolved value as is (mode `0600`, in `RUNNER_TEMP`, removed with the job). Prefer this for multi-line secrets such as kubeconfigs or certificates: the value never passes through step outputs or the shell.
- `secret`: resolved secret value, **base64-encoded**, so multi-line values survive `GITHUB_OUTPUT`. Decode it in your workflow, passing it through `env:`:

```yaml
- env:
    SECRET_B64: ${{ steps.<step-id>.outputs.secret }}
  run: printf '%s' "${SECRET_B64}" | base64 -d > secret.txt
```

## Requirements and assumptions

- The workflow runner can reach Proton services over the network.
- `pass-cli` and `jq` are installed and available in `PATH` before this action runs.
  - Recommended: use `peinser/actions/proton-pass-install` first.
  - `jq` is preinstalled on GitHub hosted runners.
- The PAT grants access to the target vault/item/field.
- When using `vault-share-id`, the Share ID must belong to the PAT session (each user/PAT gets its own Share ID for a vault).
- The provided secret reference is valid (`pass://vault/item/field`), or `vault-share-id` + item selector resolves to an existing item.
- This action currently treats an empty resolved value as an error.

## How to create and configure a PAT for CI

Use Proton Pass CLI PAT capabilities to create a dedicated token with minimal access for your pipeline.

1. Install `pass-cli` locally and log in interactively (outside CI).
2. Create a PAT with a clear name (for example: `github-actions-my-repo`).
3. Restrict PAT access to only the vaults/items needed by your workflow.
4. Copy the generated PAT value.
5. Store it as a GitHub secret (for example `PROTON_PASS_PAT`) at repository or organization level.
6. In workflows, pass it to this action via `${{ secrets.PROTON_PASS_PAT }}`.
7. Rotate or revoke the PAT when no longer needed, or on a regular schedule.

### Finding the correct Share ID for your PAT

Each user (or PAT) gets its own Share ID for a shared vault. To find the Share ID your PAT has access to, run:

```bash
PROTON_PASS_PERSONAL_ACCESS_TOKEN="<your-pat>" pass-cli login
pass-cli vault list --output json
```

Use the `share_id` from the output, not the one from your personal account.

For command details, see Proton documentation:

- https://protonpass.github.io/pass-cli/commands/login/
- https://protonpass.github.io/pass-cli/

## Usage

```yaml
jobs:
  example:
    runs-on: ubuntu-latest
    steps:
      - name: Install pass-cli
        uses: peinser/actions/proton-pass-install@v1

      - name: Resolve API token
        id: proton_secret
        uses: peinser/actions/proton-pass-secret@v1
        with:
          personal-access-token: ${{ secrets.PROTON_PASS_PAT }}
          secret-reference: pass://CI Vault/Service API/password

      - name: Use resolved secret
        env:
          SERVICE_API_TOKEN_FILE: ${{ steps.proton_secret.outputs.file }}
        run: |
          SERVICE_API_TOKEN="$(cat "${SERVICE_API_TOKEN_FILE}")"
          test -n "${SERVICE_API_TOKEN}"
          echo "Secret was resolved"
```

Using `vault-share-id` + `item-id`:

```yaml
- name: Resolve secret by share and item ID
  id: proton_secret
  uses: peinser/actions/proton-pass-secret@v1
  with:
    personal-access-token: ${{ secrets.PROTON_PASS_PAT }}
    vault-share-id: <share-id-from-pass-cli-vault-list>
    item-id: meepmeep
    field: note
```

Using `vault-share-id` + `item-title`:

```yaml
- name: Resolve secret by share and item title
  id: proton_secret
  uses: peinser/actions/proton-pass-secret@v1
  with:
    personal-access-token: ${{ secrets.PROTON_PASS_PAT }}
    vault-share-id: <share-id-from-pass-cli-vault-list>
    item-title: KUBECONFIG
    field: note

- name: Deploy with resolved kubeconfig
  env:
    KUBECONFIG: ${{ steps.proton_secret.outputs.file }}
  run: kubectl get nodes
```

## Security notes

- Inputs reach the action's script only through environment variables, never as script text, so a value containing quotes or `$(...)` cannot run as shell code. Do the same in your own steps: pass outputs through `env:` rather than `${{ ... }}` inside `run:`.
- In multi-line values, lines shorter than 8 characters are not masked: masking structural lines such as `}` or `---` would blank them in every log. Never print secret files.
- Prefer PAT login for CI; avoid username/password automation where possible.
- Keep PAT scope narrow (least privilege).
- Never print secret outputs directly to logs.
- Use GitHub encrypted secrets for PAT storage.
- The PAT's Share ID differs from your personal account's Share ID for the same vault. Always verify with `pass-cli vault list`.