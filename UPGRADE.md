# Upgrading from 1.0.0-beta.3 to 1.0.0-beta.4

This guide moves a machine running BMO 1.0.0-beta.3 to 1.0.0-beta.4. A person can follow it, or hand it to a coding
agent on the machine as `INSTALL.md` is handed. Pick the road that fits the machine:

| Road | For |
|---|---|
| A. Build from source again | An install laid from source checkouts under `~/bmo` that stays that way |
| B. Move onto the prebuilt package | An install laid from source that should come from the package from now on |
| C. Build a few services yourself on a prebuilt install | A package install where you change some services and run your own build of them |

An install already made from the `bmo` package needs none of this: `bmo upgrade` moves it to the newest of the
channel it came from.

Run every command below as the user that owns BMO, in a terminal of your own, never from inside BMO: an upgrade
restarts every service, BMO's agents among them.

## What carries over

Every road keeps the install's data and settings. Nothing below deletes or rewrites them:

- **The data root,** `~/.local/share/bmo/data`: every settings file, token, input, secret (`env/`), the chosen
  ports (`install/ports.json`) and the install's own state (`install/preset.json`). A settings file is written only
  where it does not stand; a line 1.0.0-beta.4 declares anew is added at its end, and every line already there is
  kept.
- **The databases** in PostgreSQL and the sessions in Redis or Valkey. Each service's deployment moves its own
  database forward as it starts.
- **Each service's data root** under the prefix `~/.local/share`, and the releases already deployed, so a service
  can go back to its earlier release with `bmo-testbed deploy rollback`.
- **The preset and the choices** the install was made with, and every repository added to it later.

Two files are written again on every install: the console's features file under the data root, and
`install/preset.json`, which keeps its preset, choices, added and held repositories as they were.

Each service's deployment takes the backup its repository declares before the new release goes live. Where you
keep backups of the data root and the databases yourself, take one before you start.

## Supervisors, personas and memory

An upgrade changes no supervisor already registered, its persona, its rooms or its memory, and the persona values
in `env/persona.toml` are kept. The start guide asks no one to make a supervisor where one stands.

Releases after 1.0.0-beta.4, the nightly channel among them, hold `bmo-persona` in no preset. An install made
before keeps what it injected, but an upgrade no longer moves that repository. To go on receiving its updates, add it
to the install by name once:

```sh
# a package install
bmo extension add bmo-persona
# an install from source
bmo-testbed install --add bmo-persona --index ~/bmo
```

## If you changed the source

Read this first where any repository of your install carries commits of your own. An upgrade puts the 1.0.0-beta.4
release live, not your changes: it moves each checkout to the release tag whatever branch it stands on, and
deploys that. Your commits stay in your repository, on their branch, but they are no longer what runs.

1. **Bring your change onto 1.0.0-beta.4,** in each repository you changed, and settle the conflicts:

   ```sh
   cd ~/bmo/services/web
   git fetch https://github.com/ahas/bmo-web.git tag v1.0.0-beta.4
   git checkout main
   git merge v1.0.0-beta.4
   ```

   A fork needs the tag from the original repository, as here, since `upgrade` moves a checkout to the newest
   release tag it holds.

2. **Hold each service you changed** before anything is upgraded, so the install and the upgrade leave your build
   live. 1.0.0-beta.3's testbed holds nothing, so use the new one: on road A after its step 3, on road B after its
   step 1.

   ```sh
   # road A
   bmo-testbed install --hold bmo-web --index ~/bmo
   # road B
   /usr/lib/bmo/bmo-testbed install --hold bmo-web --from https://pkg.ahas.io/units/stable
   ```

3. **Look before you move:** on road A, `bmo-testbed upgrade --index ~/bmo --dry-run` prints every checkout it would
   move and every service it would deploy, and names each held one. It fetches nothing, so run
   `git fetch --tags origin` in the checkouts first.

4. **Deploy your merged build** once the rest is at 1.0.0-beta.4, from the repository's folder, and leave it held:

   ```sh
   bmo-testbed deploy --commit "$(git rev-parse HEAD)" --local-commit --message "my build of bmo-web"
   ```

A held service still at 1.0.0-beta.3 beside a set at 1.0.0-beta.4 is not a combination that was tested, so do step 4
soon after the upgrade.

**The base libraries cannot be held** (`bmo-app-sdk`, `bmo-chat`, `bmo-text`, `bmo-ui`). A build reads each one at the
head of its main branch, never at the commit its folder stands at. A change of yours in one reaches a build only where
your main holds everything the remote's main holds and your commits on top, so run `git fetch origin` and
`git merge origin/main` on that main first. Where the two have parted, each with commits the other lacks, every
deployment that builds on the library is refused until they are merged.

## A. Build from source again

Your checkouts stand under `~/bmo`, and `bmo-testbed` under `~/.local/bin`. 1.0.0-beta.3's testbed cannot move the
install by itself, so its new release goes live first, built here.

1. **The index at 1.0.0-beta.4,** so the install reads the new presets file:

   ```sh
   git -C ~/bmo fetch --tags origin
   git -C ~/bmo checkout v1.0.0-beta.4
   ```

2. **The base libraries at 1.0.0-beta.4,** since the testbed you build next reads them from the folders beside it,
   and `bmo-app-sdk`, the base library 1.0.0-beta.4 adds:

   ```sh
   cd ~/bmo
   test -d base/app-sdk/.git || git clone https://github.com/ahas/bmo-app-sdk.git base/app-sdk
   for lib in base/app-sdk base/chat base/text base/ui; do
     git -C "$lib" fetch --tags origin && git -C "$lib" checkout v1.0.0-beta.4
   done
   ```

3. **The testbed first,** built from its 1.0.0-beta.4 tag and deployed by that new binary:

   ```sh
   cd ~/bmo/services/testbed
   git fetch --tags origin
   git checkout v1.0.0-beta.4
   cargo build --release -p bmo-testbed-cli
   ./target/release/bmo-testbed deploy --commit "$(git rev-parse HEAD)" --no-check \
     --message "upgrade to 1.0.0-beta.4: the testbed first"
   ```

   `jq -r .commit ~/.local/share/bmo-testbed/deployed.json` then names the commit of the tag, the one
   `git rev-parse HEAD` prints.

4. **What 1.0.0-beta.4 adds to the install:** the secret store `bmo-secret` and the job pipeline `bmo-pipeline`,
   which the core runs on from this release. The install verb, run on your own preset, clones what is missing and
   deploys what has no release yet, and leaves every service already deployed as it stands:

   ```sh
   state=~/.local/share/bmo/data/install/preset.json
   bmo-testbed install --preset "$(jq -r .preset "$state")" \
     $(jq -r '.with[]? | "--with " + .' "$state") --index ~/bmo
   ```

   Where it asks for a value (`needs-input`), give it with `bmo-testbed install --set <name> --index ~/bmo` on
   standard input and run the same command again. Where it stops on a `verify:` line of a service that is still at
   1.0.0-beta.3, go on to step 5; step 6 runs the checks again.

5. **Every repository to 1.0.0-beta.4:**

   ```sh
   bmo-testbed upgrade --index ~/bmo
   ```

   It fetches every checkout of the install, moves each to its newest release tag, and deploys each service whose
   live release differs, one at a time. A checkout with changes not committed stops it before anything is deployed;
   its line names which. Commit or put such work aside, then run it again. A checkout on a branch of your own does
   not stop it: it is moved to the tag as well, and your commits go out of the live release (「If you changed the
   source」).

6. **Check:** run step 4's install command again. Every line ends `ok`, the verifications among them, and
   `bmo-testbed install --status --index ~/bmo` names every repository live.

## B. Move onto the prebuilt package

The package lays every service from a built artifact, so nothing is built on the machine again. Your install keeps
its preset, its data and its settings; the checkouts under `~/bmo` are left as they are.

1. **The package,** from the `stable` channel:

   ```sh
   test -f /usr/share/keyrings/bmo.gpg \
     || curl -fsSL https://pkg.ahas.io/apt/bmo.gpg | sudo tee /usr/share/keyrings/bmo.gpg > /dev/null
   echo "deb [signed-by=/usr/share/keyrings/bmo.gpg] https://pkg.ahas.io/apt stable main" \
     | sudo tee /etc/apt/sources.list.d/bmo.list > /dev/null
   sudo apt-get update && sudo apt-get install -y bmo
   ```

2. **The guided install,** named by its path, since the `bmo` your source install linked into `~/.local/bin`
   comes first on the `PATH`:

   ```sh
   /usr/bin/bmo install
   ```

   It finds the install that stands and goes on with its preset and choices, asking none. It takes every
   repository's 1.0.0-beta.4 artifact from the channel into `~/.local/share/bmo/data/install/index`, deploys each
   over the release you built, your own changes among them unless you held that service first (「If you changed the
   source」), and keeps the channel for `bmo upgrade` and `bmo extension add`.

3. **Let the checkouts under `~/bmo` go out of the machine's registry of checkouts,**
   `~/.local/share/bmo/data/testbed/checkouts.toml`. After step 2 it lists every repository twice, once under
   `~/bmo` and once under `install/index`, and BMO's own deployments refuse a repository named twice. Delete each
   `[[checkout]]` entry whose `path` stands under `~/bmo`.

4. **Check:** `bmo-testbed install --status --from https://pkg.ahas.io/units/stable` names every repository live
   and every port.

Later, `bmo upgrade` moves the install to the channel's newest release, and `sudo apt-get update && sudo apt-get
install bmo` moves the package itself.

Never give the install verb `--from` and `--index ~/bmo` together: an install from a channel unpacks every
repository into the index it is given, and would remove your checkouts there. Keep `~/bmo` if you want it for road C,
or remove it once the package runs.

## C. Build a few services yourself on a prebuilt install

You run the package, and want to change one service, `bmo-web` say, and run your build of it in place of the
prebuilt one. Your build is deployed by the same testbed, under the same deploy root, data root and databases, so the
service keeps its data. Then you hold it, so the install and `bmo upgrade` leave it alone.

The commands below name the channel your install came from:

```sh
channel="$(cat ~/.local/share/bmo/data/install/channel)"
```

1. **The build tools** the package skipped: Rust (`curl https://sh.rustup.rs -sSf | sh`) and Bun
   (`curl -fsSL https://bun.sh/install | bash`). Where a build later stops on a missing program, install what it
   names.

2. **A folder of your own laid out like the set,** never inside `~/.local/share/bmo/data/install/index`, which every
   install and upgrade unpacks again. A service builds against the base libraries beside it, so clone those with it:

   ```sh
   git clone https://github.com/ahas/bmo.git ~/bmo-src
   cd ~/bmo-src
   for pair in base/app-sdk:bmo-app-sdk base/chat:bmo-chat base/ui:bmo-ui base/text:bmo-text services/web:bmo-web; do
     test -d "${pair%%:*}/.git" || git clone "https://github.com/ahas/${pair##*:}.git" "${pair%%:*}"
   done
   ```

   `presets.toml` in `~/bmo-src` names the folder of every repository. A road A machine has this folder already
   in `~/bmo`.

3. **Your change, on the release that runs.** `bmo-testbed install --status --from "$channel"` names the commit each repository runs. Start a branch there, change what you want and commit it:

   ```sh
   cd ~/bmo-src/services/web
   git checkout -b my-change <the commit the status names for bmo-web>
   # edit, then
   git commit -am "My change"
   ```

4. **Deploy your build:**

   ```sh
   bmo-testbed deploy --commit "$(git rev-parse HEAD)" --local-commit --message "my build of bmo-web"
   ```

   `--local-commit` lets a commit no remote holds go live, with a warning saying so. The deployment runs the
   repository's own checks first; `--no-check` skips them. It builds against the base libraries at the head of
   their main branch, as every release does.

5. **Hold it,** so the install and `bmo upgrade` leave your build live:

   ```sh
   bmo-testbed install --hold bmo-web --from "$channel"
   ```

   `bmo-testbed install --status --from "$channel"` marks it held, and `bmo upgrade` says it left it as it stands. A held
   service does not move to newer releases: bring your branch onto the next release yourself and deploy again.
   `bmo-testbed upgrade --from "$channel" --dry-run` shows what an upgrade would move before you run it.

6. **Back to the prebuilt release:** let it go, then upgrade, which deploys the channel's artifact over your build:

   ```sh
   bmo-testbed install --unhold bmo-web --from "$channel"
   bmo upgrade
   ```

Holding the testbed itself works the same way; `bmo upgrade` then runs through your build of it.

## When something fails

Every step prints one line per step with what to do next under a failure; `INSTALL.md`, 「When something fails」,
reads each kind of line. A deployment that does not go live leaves the earlier release running, and the upgrade
stops there rather than moving the rest onto a set that broke.
