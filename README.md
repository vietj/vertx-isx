# vertx-isx

[isx](https://isx.run) templates for Vert.x 5 development: one throwaway container per task, with Claude Code, IntelliJ and a copy of your local Vert.x checkout.

## Contents

- `images/tpl-vertx5`: Temurin 11 (default) + 25, SDKMAN, Maven, Claude Code, IntelliJ backend
- `tools/`: `temurin-11`, `temurin-25`, `sdkman`, `idea-vertx5` (registers JDK 11 and 25 in IntelliJ, with 11 as the default, so Maven doesn't activate the `java21` profile)
- `examples/tpl-vertx-core.yaml`: per-user project template

## Setup

Requires isx 0.6.3+ and, for IntelliJ, JetBrains Gateway (`brew install --cask jetbrains-gateway`).

1. Add this repo to `~/.config/incus-spawn/config.yaml`:
   ```yaml
   searchPaths:
     - ~/path/to/vertx-isx
   ```
2. Copy `examples/tpl-vertx-core.yaml` to `~/.config/incus-spawn/images/` and set `host-source` to your vert.x checkout.
3. Build:
   ```bash
   isx build tpl-vertx5 --with-descendants
   ```

## Usage

```bash
isx branch fix-abc --from tpl-vertx-core   # new container, copy of your checkout (all local branches)
isx run fix-abc                            # Claude
isx shell fix-abc                          # shell
git fetch fix-abc                          # on your machine: bring back committed work
isx destroy fix-abc                        # done
```

IntelliJ: run `isx`, select the instance, press F9, then choose "Open repo in Gateway".

Java 25: `sdk use java 25` in a shell, or `JAVA_HOME=$HOME/.sdkman/candidates/java/25 mvn ...` for a single command.

## Notes

- Rebuilding a template doesn't change existing containers.
- `idea-vertx5` hard-codes `IntelliJIdea2026.3`. Update it when the IntelliJ backend version changes.
- Tested on Apple Silicon only.
