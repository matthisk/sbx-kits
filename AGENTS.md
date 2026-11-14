# AGENTS.md

Guidance for agents working in this repo. See `README.md` for an overview of the kits.

## What this repo is

Independent Docker Sandboxes (`sbx`) **v3 mixin kits**, one directory each. They share no code. Each kit is a `# syntax=docker/sandbox-kit:3` YAML file, built by BuildKit and published to Docker Hub under `docker.io/matthisk/`.

| Directory | Kit file | Published image | Versioning |
|---|---|---|---|
| `nix-direnv-kit/` | `nix-direnv-kit.yaml` (+ `nix-direnv-kit.dockerfile`, `scripts/`, `nix.conf`, `local-cache/`) | `docker.io/matthisk/nix-direnv-kit` | `version:` field in the yaml, semver tags |
| `maven-sbx/` | `kit.yaml` | `docker.io/matthisk/maven-sbx` | no `version:` field, `:latest` |
| `gradle-sbx/` | `kit.yaml` | `docker.io/matthisk/gradle-sbx` | no `version:` field, `:latest` |
| `artifactory-sbx/` | `kit.yaml` | `docker.io/matthisk/artifactory-sbx` | no `version:` field, `:latest` |

Only `artifactory-sbx` documents its image name and `:latest` tag. The `maven-sbx` and `gradle-sbx` names above follow the same pattern but are not confirmed anywhere in the repo. Check Docker Hub, or ask the user, before the first push.

## Ground rules

- **Never put real credentials in a kit.** The proxy injects them from `sbx secret`, and the sandbox only sees a sentinel. Don't hardcode usernames or passwords, and don't add examples with real values.
- Keep each kit self-contained. Don't add cross-kit imports.
- `/etc/sandbox-persistent.sh` is shared between kits and sourced before every shell command. Only append to it, idempotently (guard with a marker), and keep it fast and quiet. Never add shell completions to it.
- When you change a kit's behaviour, args or limits, update that kit's `README.md` in the same change. If you add or remove a kit, update the root `README.md` and the table above.
- Several lifecycle files use `overwrite: false`. Existing sandboxes keep their old files, so mention that in the README when a change depends on it.

## Validate and test locally

```sh
sbx kit validate ./<kit-dir>

# Try it in a real sandbox. Use a NEW sandbox name after each edit:
# restarting an existing sandbox keeps its recorded kit configuration.
sbx create --name kit-test <WORKLOAD> ~/code/some-project --kit ./<kit-dir>
sbx exec kit-test bash -c '<check>'
```

Notes:

- `<WORKLOAD>` must be a v3 workload kit. See `nix-direnv-kit/README.md` for the `kit.shortcuts` setup.
- Credential kits only apply credentials at sandbox creation. Add them with `--kit` when creating the sandbox, not with `sbx kit add` on a running one.
- `sbx policy log` shows what the network policy blocked.

## Publishing a new version to docker.io

Publish after a kit has changed and been validated and tested. Pushing to Docker Hub is outward-facing and hard to undo, because tags may be pulled and cached. **Confirm with the user before you push**, and don't push as a side effect of another task.

Prerequisites: `docker login` as the `matthisk` Docker Hub account (or an account with push rights), and Docker with `buildx`.

The commands below are run from the repo root. Paths are relative to it.

### nix-direnv-kit (versioned, multi-arch)

1. Bump `version:` in `nix-direnv-kit/nix-direnv-kit.yaml` using semver. The current value is `0.2.0`. Use a patch bump for fixes, a minor bump for new args or behaviour, and a major bump for breaking changes.
2. Update the `--kit docker.io/matthisk/nix-direnv-kit:<VERSION>` examples in `nix-direnv-kit/README.md` to the new version.
3. Validate:
   ```sh
   sbx kit validate ./nix-direnv-kit
   ```
4. Build and push both architectures under the same tag:
   ```sh
   cd nix-direnv-kit
   docker buildx build . -f nix-direnv-kit.yaml \
     --platform linux/amd64,linux/arm64 \
     -t docker.io/matthisk/nix-direnv-kit:<VERSION> --push
   ```
5. Verify the tag exists:
   ```sh
   docker buildx imagetools inspect docker.io/matthisk/nix-direnv-kit:<VERSION>
   ```
   It should list both `linux/amd64` and `linux/arm64`.
6. Commit the version bump and README changes.

### maven-sbx, gradle-sbx, artifactory-sbx (`:latest`)

These kits have no `version:` field, and their READMEs reference `:latest`. Build the kit file with the `docker/sandbox-kit:3` frontend and push:

```sh
cd <kit-dir>
sbx kit validate .
docker buildx build -f kit.yaml -t docker.io/matthisk/<kit-dir>:latest --push .
```

- `sbx kit push` (v0.50.1) only accepts `spec.yaml` kits, so don't use it. These are v3 source kits and go through `docker buildx build`.
- If the user wants a pinned tag, push it as well, for example `-t docker.io/matthisk/<kit-dir>:<VERSION>` alongside `:latest`.
- Verify with `docker buildx imagetools inspect docker.io/matthisk/<kit-dir>:latest`.

### After publishing

- Tell the user which image and tag was pushed and the digest from the push output.
- Existing sandboxes don't pick up a new kit version on their own. Users need to create a new sandbox with the new tag.
- Docker Hub is in sbx's default `kit.allowedSources`. Other sources must be allowed with `sbx settings set kit.allowedSources`.
