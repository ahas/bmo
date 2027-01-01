# Installing BMO

This runbook is for a coding agent (Claude Code, Codex or another) installing BMO on the machine it runs on. A
person hands you one line, "Read https://bmo.ahas.io/install.md and install BMO on this machine", and you carry out
everything below yourself. Read it whole before the first command.

BMO is installed from its package: the `bmo` package from BMO's APT repository, whose guided install lays the chosen
install down from the package host's channel, every repository as a built artifact, with nothing cloned or built on
this machine (bmo-testbed's `docs/artifacts.md`). The channel below is `nightly`, the newest head of every main branch.
The newest release stands in the `stable` channel: where the person asks for it, write `stable` for `nightly` in the
addresses below and run `bmo install` without `--nightly`.

## How you work

- **You run every command.** Never ask the person to run a command, edit a file or follow steps. Ask them only for
  what only they have: which kind of install they want, a chat bot's token, their own account names, a password they
  choose, a domain, a sign-in in a browser, and root's password where the machine asks for one.
- **Ask everything you need at once.** Gather the questions of a stage into one message, in the person's language,
  rather than one at a time.
- **A secret never stands in a command line, a log or your answers.** Write a value the person gives you into a
  temporary file with your file-writing tool, hand the file to the command on standard input, then delete it.
  Never print a token file, a settings file or a secret back.
- **Everything is idempotent.** Every step below checks first and does nothing where its work stands. When
  anything fails, mend what the message names and run the same step again; a rerun continues where the last one
  stopped.
- **Never stop at a failure without saying why.** Where you cannot mend something yourself, tell the person in one
  sentence what is missing and what it is for.

## 1. Ask which install

Ask the person one question, offering the three installs in one line each, in their language:

| Install | For |
|---|---|
| Basic | The core of one person's BMO: the console, the agents, memory, jobs, web reading, reports and vision |
| All-in-one | Everything public: every unit the set ships, both chat services and the machines' and cards' units. Offered only once the channel carries every unit it names; the guided install says where it does not yet |
| Custom | Basic, plus the extensions the person picks, such as `bmo-research`, `bmo-project`, `bmo-note` or `bmo-calendar` |

For Basic and Custom, ask in the same message where they will talk to BMO: the web console only, Telegram
(`bmo-telegram`) or Discord (`bmo-discord`). All-in-one installs both.

Note the person's language: BMO answers them in it (the receiver's `receiver.language` input below).

## 2. Check the machine

Run each check; what to do where it fails stands beside it.

| Check | Command | Where it fails |
|---|---|---|
| Linux | `uname -s` | BMO runs on Linux. Tell the person this machine cannot host it |
| A Debian or Ubuntu family system | `. /etc/os-release && echo "$ID $VERSION_ID"` | The package is a Debian package. Tell the person the machine is not supported |
| 64-bit x86 | `dpkg --print-architecture` (`amd64`) | The package is built for `amd64` alone. Tell the person the machine is not supported |
| systemd | `test -d /run/systemd/system` | The package runs BMO's services as systemd user units. Tell the person the machine is not supported; where they want BMO on their own PC without a server, the All-in-One desktop app is for that |
| Not root | `test "$(id -u)" -ne 0` | Install as an ordinary user; ask the person which user owns BMO, and work as that user |
| Disk | `df -BG --output=avail "$HOME"` shows 20 GB or more | The releases need the room; ask the person to free some or pick another machine |
| CPU features | `grep -qw avx2 /proc/cpuinfo && echo holds-avx2` | BMO builds and runs on any x86-64 CPU and asks no AVX, AVX2 or later feature of the machine. Where a build ends on `Illegal instruction` with `CPU lacks AVX support`, a prebuilt native module assumed a feature this CPU lacks: move that module off the version that assumes it. The install's own `machine:cpu` line names what the machine holds, and a `cpu:…` line fails only where a repository's declaration says it needs the feature |
| Root for packages | `sudo -n true` | See 「Getting root once」 |
| The package host reachable | `curl -fsS -o /dev/null https://pkg.ahas.io/apt/dists/nightly/InRelease` | Where `curl` is not found, run this check after step 3's first command, which installs it. Where the network is down, say so |

### Getting root once

Installing the package, the database role and lingering need root. Where `sudo -n true` fails, ask the person to
let this session use sudo: in Claude Code they type `! sudo -v` in the prompt, which asks for their password on
their own terminal; in another harness, ask them how it lets a command run as root. Never ask for the password
itself in the chat. Then check `sudo -n true` again. Do this before step 3 and again before step 4 where the
ticket has run out, since both run `sudo`.

### What the machine must already hold

The package and the guided install between them bring everything the set runs on: every system package the
`bmo` package depends on (PostgreSQL, Redis, ffmpeg, Python and the rest), Redis raised to 6.2 or later, the
PostgreSQL role for this user, lingering so the services run without a login, LiteLLM's proxy through `pipx`,
Claude Code where it is missing, and Google Chrome where no browser stands. What they cannot bring is what only
a person can do and what a build from source needs:

- **The heavy programs**, which only some features use. The install goes on without them, says on a `✓` line
  what rests, and gives the command that turns it on:

  | Rests | Until | Turned on by |
  |---|---|---|
  | Opening and changing office files in the console | Docker answers this user | `sudo apt-get install -y docker.io && sudo usermod -aG docker "$USER" && sudo systemctl restart "user@$(id -u).service" && systemctl --user restart bmo-artifact-office.service` |
  | Reading Word, Excel, PowerPoint and Hangul files | LibreOffice is installed | `sudo apt-get install -y libreoffice-core libreoffice-writer libreoffice-calc libreoffice-impress` |
  | Reading HWP and HWPX files | The Hangul filter is installed | `sudo apt-get install -y libreoffice-h2orestart default-jre-headless` |
  | The face on another screen and the voice's script studio | The machine's nginx includes the proxy files | Step 6 |

  The command for Docker restarts this user's service manager, so every user service of theirs restarts with it.
- **A service that needs what the machine may not have** can be left for later (step 5): the voice (a machine
  with an NVIDIA card), the remote machine hub (`jake`: a domain and a web server), the remote desktop (a GNOME
  desktop) and the two chat services (their bot tokens). `bmo extension add <name>` turns one on.
- **A model provider connected**, such as a Claude account only the person can sign in to. The install ends without
  one; it is connected when the supervisor is made (step 7).
- **Building the set from its source instead of from a channel** — a `bmo-testbed install` with no `--from` —
  needs the compilers too, and the install's `needs:` lines name each with its own command: Rust through
  `curl https://sh.rustup.rs -sSf | sh`, Bun through `curl -fsSL https://bun.sh/install | bash` (it is looked for
  at `~/.bun/bin/bun`), git, rsync, `jq`, `curl`, `systemd-run`, `pg_isready`, and Zig `0.16.0` on the `PATH`
  for the one program built from source, the terminal host `herdr`.
- **Lingering and the database role**, which the guided install does with root (`loginctl enable-linger`, and a
  PostgreSQL role that may create databases); an install run straight from source expects both to stand already.

Where a `needs:` line fails, its `detail` says what the program is for and `next` where it comes from; every need
of every repository of the preset is asked in one pass, so the whole list is in one run's lines.

## 3. Install the package

Add BMO's APT repository with its signing key, then install the `bmo` package, which brings every system package
the set runs on (PostgreSQL, Redis, ffmpeg, Python 3.11 and the rest):

```sh
command -v curl > /dev/null && test -e /etc/ssl/certs/ca-certificates.crt \
  || { sudo apt-get update && sudo apt-get install -y curl ca-certificates; }
test -f /usr/share/keyrings/bmo.gpg \
  || curl -fsSL https://pkg.ahas.io/apt/bmo.gpg | sudo tee /usr/share/keyrings/bmo.gpg > /dev/null
test -f /etc/apt/sources.list.d/bmo.list \
  || echo "deb [signed-by=/usr/share/keyrings/bmo.gpg] https://pkg.ahas.io/apt nightly main" \
     | sudo tee /etc/apt/sources.list.d/bmo.list > /dev/null
sudo apt-get update
sudo apt-get install -y bmo
```

## 4. Run the guided install

The guided install, `bmo install --nightly`, does what only root makes and what no system package carries, then
lays the install down from the nightly channel and keeps that channel for later upgrades and extensions. It reads
which install to make from standard input, one line each: the install (`1` Basic, `2` All-in-one, `3` Custom); for Custom,
the extensions separated by spaces; and for Basic and Custom, the chat service (`1` the console only, `2` Telegram,
`3` Discord). For Basic with Telegram:

```sh
printf '%s\n' 1 2 | bmo install --nightly
```

For Custom with research and notes, and Discord:

```sh
printf '%s\n' 3 'bmo-research bmo-note' 3 | bmo install --nightly
```

Only these choices are piped. A value only the person has, such as the console's name and password, is never
read from a pipe: a line beyond the choices is left unread, and step 5 gives each value with `--set`.

It prints each step as a check (`✓`) or a cross (`✗`) with the next thing to do under it, and a value only the person
has as a question (`?`). On its way it:

- brings Redis to 6.2 or later where the system's is older, starts PostgreSQL and Redis, gives this user a
  PostgreSQL role that may make databases and turns on lingering, so the services run without a login;
- installs LiteLLM's proxy (with `pipx`), Claude Code where it is missing, and Google Chrome where no browser
  stands;
- runs the install until it ends or waits for a value, then adds each extension.

Where a value is needed, it names each one with its `--set` command, and with its `--later` command where the
service may be left for later, then ends with code 3; step 5 gives them. Where the input ends before a choice was
given, it says which answer it waits for and ends with code 3.

## 5. Give the values only the person has

The install itself is the testbed's `install` verb, which the package holds, run on the channel the guided install
kept:

```sh
installer=/usr/lib/bmo/bmo-testbed
channel=https://pkg.ahas.io/units/nightly
"$installer" install --preset basic --from "$channel"
```

Name the install the person chose: `basic` for Basic and Custom, `all-in-one` for All-in-one. The presets an
operator installs by hand are `core` (the core services alone, `STRUCTURE.md`, 「The core」), `server` (one person's
set on a machine with no desktop), `personal` (the same and the remote desktop, which needs a GNOME session on the
machine), `team` and `operator`; each repository of a preset is asked for its own needs, so the desktopless machine
takes `server` rather than stopping on a program only the remote desktop wants. Where the guided
install stopped while adding an extension (its last line said it was adding one), run
`"$installer" install --add <extension> --from "$channel"` instead. Every step prints one
JSON line, `step`, `status`, `detail` and `next`; read every line and act on its status:

| Status | What you do |
|---|---|
| `ok` | Nothing; it is done. One whose `next` holds a command says what rests until that command is run: tell the person (step 8). The `done` line's `next` is the console's address |
| `planned` | A settings file waiting for a file a service makes once it runs; it is written later in the same run |
| `needs-input` | A value only the person has. `detail` says what it is and where they find it; the step is `input:<name>`. Gather every `needs-input` of the run, ask the person for all of them in one message, and keep each as below. One carrying `later` belongs to a service that may be left for later |
| `failed` | `detail` says what went wrong and `next` what to do. Mend it, then run the install again |

The run stops at the end of a stage where a step failed or waits for input, and the last line, `done`, says how it
stands. Exit codes: 0 done, 1 a step failed, 2 the words were refused, 3 waiting for input.

### Keeping an input

Write the value into a temporary file with your file-writing tool, then:

```sh
"$installer" install --set <name> --from "$channel" < /path/to/the-temporary-file && rm /path/to/the-temporary-file
```

`--set` is the only road a value takes here. An empty value, or one that breaks the input's rule, is refused with
that rule and exit code 2, and nothing is written: ask the person again. The value is kept where the repository's
declaration says, in the secret store (`~/.local/share/bmo/data/env/`) for a secret. The inputs are these; each
line's `detail` says the rest:

| Input | What it is |
|---|---|
| `web.owner-name`, `web.owner-password` | The name and password the person signs in to the console with; they choose both. The name is 1 to 254 characters on one line, the password 8 to 200 characters |
| `web.public-address` | The console's address as the person will open it; `http://127.0.0.1:3210/bmo/` unless they put it behind a domain |
| `web.listen-host` | The address the console listens on. Never asked: it stands at `127.0.0.1`, and only a reverse proxy standing on another host needs it given with `--set` as the address that proxy reaches this machine at |
| `receiver.owner-sender`, `receiver.language` | The person's own id on their chat service, and the language BMO answers them in. Never asked: they stand at `0` and `en` until given with `--set` |
| `telegram.bot`, `telegram.api-id`, `telegram.api-hash` | Telegram: the bot's token from @BotFather, and the id and hash of a Telegram app from https://my.telegram.org |
| `discord.bot` | Discord: the bot's token |
| `voice.node-ssh`, `jake.public-name`, `jake.download-address`, `jake.publish-folder`, `remote.desktop-password` | All-in-one only: the SSH login of a machine with an NVIDIA card, the remote machine hub's public name, the HTTPS address its agent downloads are served at, the folder they are published into and the GNOME remote login's password. None has a default: every address is the person's own deployment's |

Never invent a value. Where the person does not know one, tell them where `detail` says it is found.

### Leaving a service for later

Where the person has no value for a service yet, or the machine cannot run it, leave it out:

```sh
"$installer" install --later <repository> --from "$channel"
```

Only a repository the chosen install brings, that is not live yet and whose declaration allows it can be left:
`bmo-voice`, `jake`, `bmo-remote`, `bmo-telegram` and `bmo-discord` in All-in-one. One whose required program is
missing is left by itself, on a line saying why. A left service is not deployed, checked or upgraded until
`bmo extension add <repository>` adds it.

Once every value is kept or its service left, run `bmo install --nightly` again with nothing piped to it: it goes on where it stopped
with the install chosen the first time, the extensions picked then among it, and asks no question of them again.

### What the install does, in order

1. Resolves the install from the channel's presets file and keeps it in
   `~/.local/share/bmo/data/install/preset.json`.
2. Takes each repository's artifact from the channel (`clone:<repository>`), its digest and signature checked
   before it is unpacked; nothing is built.
3. Reads each repository's `install.toml`: the programs, ports, tokens, inputs, databases and settings it needs.
4. Checks every program (`needs:`), what the CPU is able of (`machine:cpu`) and every feature a repository
   declares (`cpu:`), every repository each build reads from outside its own checkout (`builds-against:`), every
   port (`port:`) and every input (`input:`).
5. Makes the tokens, the PostgreSQL databases and every settings file, and the console features file that leaves
   out what the install does not hold.
6. Puts each repository's release live, one at a time, in the install's order, through the testbed's deployment,
   and runs its after-steps, the first console account among them.
7. Asks every service's health and runs the repositories' own verifications.

It makes no supervisor, the agent the person talks to. Step 7 below does.

## 6. Verify

Once the guided install ends with "BMO is installed":

```sh
"$installer" install --status --from "$channel"
```

Every line must be `ok`. Then check by hand what a person would see:

- Open the console's address (the `done` line's `next`) with `curl -fsS -o /dev/null -w '%{http_code}\n' <address>login`;
  it answers 200.
- For All-in-one, the `verify:…:proxy` lines passed without resting: the install writes the web paths of the face
  and the script studio as files under the data root's `proxy/` folder, and the machine's nginx includes them once.
  Where such a line says what it checks rests, ask the person to let you use root (「Getting root once」), add `include <data root>/proxy/*.conf;` inside
  the nginx server block that serves the console's address, check it with `sudo nginx -t`, reload nginx with
  `sudo systemctl reload nginx` and run the install again.
- For a chat service not left for later, the verification line of `bmo-telegram` or `bmo-discord` passed.

## 7. Make the supervisor

The supervisor is the person's own assistant. It has a name, a model and, if they want one, a persona. The person
may make it themselves: on the first sign-in the console's start guide asks for a name and picture, a model and a
persona, lets them hear a greeting, and opens the first conversation. Where they would rather do that, tell them so
and go on to step 8.

Where they want you to make it, ask these in one message:

- the name it goes by;
- the model it answers on, from the providers connected below;
- its persona: none, which is plain and polite and is the default, a few lines of their own on how it should
  behave and talk, or one from the public plugin lists.

A supervisor answers only on a model provider that is connected. From this shell you can connect Claude Code
(`claude-code`); every other provider's key is entered on the console, where the start guide connects it, so leave
the supervisor to the console where the person wants one of those. For Claude Code the person signs in once, which
only they can do: they run `claude` on this machine and type `/login` (in Claude Code they type `! claude` in the
prompt). Then give that login to their account, since a login no account owns answers nobody:

```sh
bmo agent --account-add owner --path "$HOME/.claude" --kind directory --owner <account number>
```

The first console account of a new install is number 1. `bmo agent` lists the logins and which providers are on.
The model is one the provider serves, such as `claude-sonnet-5` or `claude-opus-5`.

Where they want a persona from the public lists, show them what the lists hold, popular first (`--sort newest` or
`--sort name` for another order, `--search <words>` to narrow), then what the one they pick holds, and add it at
the commit shown:

```sh
bmo supervisor persona list
bmo supervisor persona show <owner>/<name>
bmo supervisor persona add <owner>/<name> --commit <commit shown> --provider <provider> --model <model>
```

`add` installs it only past a review, on the model named where no supervisor stands, and prints the name of each
persona it holds. Pass the one they want with `--persona-item <name>` to `greet` and `add` below, in place of
`--persona-file`. Where the lists are not read or the review refuses it, tell them why and go on with a persona of
their own or none.

Write a persona of their own into a temporary file and pass it with `--persona-file`; leave the flag out for none.
Let them hear the choice first:

```sh
bmo supervisor greet --label "<name>" --provider <provider> --model <model> --language <their language code>
```

It prints the one line the supervisor would greet them with and keeps nothing. Show it to them, change what they
want changed and greet again. Once they are content, make it, with the same flags and without `--language`:

```sh
bmo supervisor add --label "<name>" --provider <provider> --model <model>
```

It belongs to the platform's one administrator, the first console account, and the greeting goes out on that
account's login. Where the install has several administrators, none, or is standalone, add `--owner <account number>`
to both commands. Delete the persona file afterwards. What was chosen can be changed later in the supervisor's
settings on the console.

With a chat service, ask the person to send their bot one message now and check that BMO answers.

## 8. Report to the person

Tell them, in their language and in a few lines:

- the console's address and the name they sign in with (never the password);
- the install chosen and the chat service;
- the supervisor made, by name, or that the console's start guide makes it on their first sign-in;
- that `bmo` lists BMO's commands, `bmo extension list` the extensions they can add and `bmo upgrade` moves BMO to
  the channel's newest;
- what rests and which services were left for later, each with the command that turns it on.

## What the install keeps true

These hold for every install, and a program that packages BMO for one person's computer relies on them as you do:

- **Everything stands under one data root and one prefix.** Settings, tokens, inputs and the install's own state
  stand under the data root (`--data-root`, `~/.local/share/bmo/data` by default); every service's releases stand
  under the prefix (`--prefix`, `~/.local/share` by default). A repository placed anywhere else is a failed `place:`
  line, never a silent split.
- **PostgreSQL and Valkey are whichever the words name.** `--postgres-host`, `--postgres-port` and `--valkey` (or
  `PGHOST`, `PGPORT` and `BMO_INSTALL_VALKEY`) point the install and every service at a server of the person's own
  or one bundled with BMO; the system's are only the default.
- **No port is fixed.** A port another program holds moves to the next free one, and every port chosen is kept in
  `install/ports.json` under the data root, which `--status` lists.
- **Progress is data.** Every step is one JSON line and `--status` answers each repository and port as one, so a
  progress screen reads `step` and `status` and shows `detail` to the person.
- **Services are programs.** On a server each service runs as a systemd user unit its deployment keeps; each runs
  one program reading its settings from the data root.
- **A machine without systemd runs the set under the testbed's supervisor.** It runs the same unit files, and its
  stand-ins carry every `systemctl --user`, `systemd-run --user` and `journalctl --user` call of the install and
  the services to it (bmo-testbed's `docs/supervise.md`). The all-in-one desktop app installs and runs BMO this way
  on a person's own computer, and on Windows inside a WSL 2 distribution of its own.
- **No address points at another deployment.** Every address a service, an installer or a download names is the
  person's own deployment's, given as an input; none has a default naming anybody else's servers.

## Later

- **Continue a stopped install:** run the same guided install again.
- **Add an extension:** `bmo extension list` lists every extension the channel carries, the installed ones marked,
  and `bmo extension add <name>…` adds each, for example `bmo-research` or `bmo-project`, asking each value it
  waits for as the guided install does. Once BMO runs on the machine, this is BMO's own work, the supervisor's alone:
  it adds an extension only on the person's approval for that one repository, and none of its jobs or workers ever
  does. Add one yourself only while you are installing, before BMO answers.
- **See how it stands:** `"$installer" install --status --from "$channel"`.
- **Run a build of your own of a service,** a fix or a change of yours: clone that repository with the base
  libraries beside it into a folder of your own, never under the install's `install/index`, put your commit live with
  `bmo-testbed deploy --commit <your commit> --local-commit`, which says so on a warning because no remote holds it,
  then `bmo-testbed install --hold <repository> --from "$channel"`, so the install and `bmo upgrade` leave your build
  live instead of laying the channel's artifact over it. `--unhold` and `bmo upgrade` put the channel's release back.
  `UPGRADE.md`, road C, walks through it. Take a fix upstream as soon as you can: a release laid that way is lost
  with the disk.
- **Back up:** nothing is backed up until `~/.local/share/bmo/data/env/backup.toml` stands; until it does the
  backup's own unit says so once an hour and ends well, so no failed unit stands on a new machine
  (bmo-testbed's `docs/backup.md`, 「The settings」).
- **Move to a newer state of the set:** `bmo upgrade` moves every repository of the install to the newest of the
  channel the install came from, the testbed first; `sudo apt-get update && sudo apt-get install bmo` moves the
  package itself. It restarts every service, BMO's agents among them, so run it yourself in a terminal, never from
  inside BMO.
- **Move a machine from 1.0.0-beta.3:** `UPGRADE.md` gives the roads, from source and onto the package, and what
  carries over.

## When something fails

| Line | Likely cause and mend |
|---|---|
| `apt-get` cannot find `bmo` | The APT source of step 3 is missing or `apt-get update` did not run: add it and update again |
| `clone:…` failed | No network, or the channel does not carry that repository's artifact yet: say so to the person |
| `needs:…` failed | Its `detail` says what the program is for and `next` the command or package that brings it: run or install that, then rerun |
| `--set` refused (exit code 2) | The value is empty or breaks the input's rule, which the refusal states: ask the person again |
| The guided install ends with code 3 | It waits for an answer or a value and names each, with its command where it is a value (step 5) |
| `cpu:…` failed | A repository declared a CPU feature this machine lacks. Read its `detail`: the set asks no feature of its own, so the declaration or the machine is what changed |
| `builds-against:…` failed | The repository builds against a checkout that is not there. Its `detail` names the manifest, the path as it is written and where the build looks; clone what it reads there, or add it to the preset's `clone` list, then rerun |
| `port:…` failed | Another program listens on that port: find it with `ss -ltnp 'sport = :<port>'` and tell the person which program it is before stopping anything |
| `database:…` failed | PostgreSQL is not running (`systemctl status postgresql`) or the user may not make databases: run the guided install again, which gives the role |
| `deploy:…` failed | Its `detail` carries what the deployment ended on, the failed step and the end of what that step said. Where that is not enough, read the deployment's journal, the command in `next`; mend what it names, then rerun |
| `after:…` failed | Its `detail` quotes what the step said; mend it and rerun. Never delete a settings file to start over: settings are written once and kept |
| `verify:…` failed | The service is up but does not do its work yet: read its journal with `journalctl --user -u <unit>` |
