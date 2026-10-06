This guide takes you from installing `hydra-plugin` to writing a resolver,
building a portable Wasm module, validating a package, signing a release, and
testing it in Hydra. It covers Linux, macOS, and Windows, and the five supported
languages: Rust, JavaScript, Python, Go, and C.

**Tool names:** `hydra-plugin-cli` is the release archive name;
`hya-plugin-cli` is the Cargo package name; `hydra-plugin` is the executable
(`hydra-plugin.exe` on Windows). `hydra plugin …` belongs to the separate Hydra
download CLI and manages or executes plugins.

The executable tests recorded at the end were run on **2026-10-06, macOS ARM64**
using the requested `target/release/hydra-plugin`. That binary reports
`hya-plugin-cli 1.0.5`. The supplied release screenshot shows **1.0.6** archives;
an archive filename does not establish the version of an existing local binary.
Linux and Windows commands below are platform instructions, not claims of local
execution on those operating systems.

## Contents

- [What a plugin does](#what-a-plugin-does)
- [Install the authoring tool](#install-the-authoring-tool)
- [Install language prerequisites](#install-language-prerequisites)
- [Create your first project](#create-your-first-project)
- [Understand the project files](#understand-the-project-files)
- [Write a resolver](#write-a-resolver)
- [Configure claims, permissions, and settings](#configure-claims-permissions-and-settings)
- [Build, validate, and pack](#build-validate-and-pack)
- [Sign a release](#sign-a-release)
- [Run and debug in Hydra](#run-and-debug-in-hydra)
- [Test an actual download locally](#test-an-actual-download-locally)
- [Troubleshooting](#troubleshooting)
- [Command reference](#command-reference)
- [Recorded executable tests](#recorded-executable-tests)
- [Further reading](#further-reading)

## What a plugin does

A resolver receives a page or file URL and returns a **download plan**. Hydra
performs the transfer. A plan can describe files, video, audio, subtitles, or an
ordered collection of URLs that will be resolved when their jobs start.

Every supported language produces a core Wasm module implementing Hydra API 1.
The module and manifest travel together in a ZIP-format `.hyaplugin` package.
The same package can run in compatible Hydra installations on Linux, macOS, and
Windows. Build tools must match your development computer, but the guest module
is Wasm rather than a native x64 or ARM64 executable.

Each hook runs in a fresh Wasm instance. Global variables are not persistent
storage between calls. Use host settings or storage calls when you need state.
Wasm cannot directly access your desktop filesystem, network, or process APIs;
I/O goes through Hydra host calls and granted permissions. A plugin that invokes
an external program still needs that program on the end user's platform.

`validate` checks package integrity and the guest contract. It does **not** test
whether a resolver returns a usable plan or succeeds against a real service.
Use Hydra's plugin test and resolve commands for behavior tests.

## Install the authoring tool

### Choose the release archive

Download from [Hydra releases](https://github.com/ja7ad/hydra/releases).
The supplied 1.0.6 release screenshot lists:

| Development computer | Archive |
| --- | --- |
| Linux x64 | `hydra-plugin-cli-1.0.6-linux-amd64.tar.gz` |
| Linux ARM64 | `hydra-plugin-cli-1.0.6-linux-arm64.tar.gz` |
| macOS Intel | `hydra-plugin-cli-1.0.6-macos-amd64.tar.gz` |
| macOS Apple Silicon | `hydra-plugin-cli-1.0.6-macos-arm64.tar.gz` |
| Windows x64 | `hydra-plugin-cli-1.0.6-windows-amd64.zip` |
| Windows ARM64 | `hydra-plugin-cli-1.0.6-windows-arm64.zip` |

These are the **authoring tool** archives. Install the separate Hydra CLI or
application as well when you want to run your plugin.

### Linux and macOS

Extract the archive you downloaded, then enter its extracted directory:

```sh
tar -xzf hydra-plugin-cli-1.0.6-macos-arm64.tar.gz
cd hydra-plugin-cli-1.0.6-macos-arm64
./hydra-plugin --version
./hydra-plugin --help
```

Substitute the Linux or Intel archive and directory names when appropriate.
For a user-local installation:

```sh
mkdir -p "$HOME/.local/bin"
cp hydra-plugin "$HOME/.local/bin/hydra-plugin"
chmod +x "$HOME/.local/bin/hydra-plugin"
export PATH="$HOME/.local/bin:$PATH"
hydra-plugin --version
```

Add the `export PATH=…` line to your shell's startup file to retain it in new
terminals. If macOS blocks execution, inspect the download in System Settings →
Privacy & Security and approve the trusted executable there.

### Windows PowerShell

```powershell
Expand-Archive .\hydra-plugin-cli-1.0.6-windows-amd64.zip -DestinationPath .\hydra-plugin-tools
Get-ChildItem .\hydra-plugin-tools -Recurse -Filter hydra-plugin.exe
```

Enter the directory containing the executable, then run:

```powershell
.\hydra-plugin.exe --version
.\hydra-plugin.exe --help
$env:Path = "$PWD;$env:Path"
hydra-plugin.exe --help
```

That PATH change lasts for the current PowerShell session. For permanent use,
move the extracted directory to a stable location and add it to your user PATH
through Windows Environment Variables. Commands in the rest of this guide use
`hydra-plugin`; PowerShell can find `hydra-plugin.exe` once it is on PATH. With no
PATH entry, prefix local executable calls with `.\`.

### Build the tool from the repository

From a Hydra checkout with the repository's Rust prerequisites installed:

```sh
cargo build --release --locked -p hya-plugin-cli
```

The output is `target/release/hydra-plugin` or
`target\release\hydra-plugin.exe`. To install from the checkout:

```sh
cargo install --path crates/hydra-plugin-cli --locked
```

Published crate installation is `cargo install hya-plugin-cli --locked` **when
the desired version is available on crates.io**. Release binaries bundle their
SDK assets; plugin authors do not need to clone Hydra.

## Install language prerequisites

| Language flag | Prerequisites | Entry file |
| --- | --- | --- |
| `rust` | Rust/Cargo and the `wasm32-wasip1` target | `src/lib.rs` |
| `nodejs` (alias `javascript`) | Node.js 18+, Rust/Cargo, `wasm32-wasip1` | `plugin.js` |
| `python` | Python 3.8+, Rust 1.95+, `wasm32-wasip1` | `plugin.py` |
| `go` | Go 1.24+ | `main.go` |
| `c` | wasi-sdk and `WASI_SDK_PATH` | `plugin.c` |

Use the vendored SDK guide for the requirements of the particular CLI version
that generated your project. Modern stable Rust is the practical starting point
for Rust and JavaScript; the Python runtime explicitly requires Rust 1.95+.
Rust installation is documented at [rustup](https://rustup.rs/). On all three
platforms, after installing Rust:

```sh
rustup target add wasm32-wasip1
rustc --version
cargo --version
rustup target list --installed
```

Install Node from [Node.js](https://nodejs.org/en/download), Python from
[Python](https://www.python.org/downloads/), or Go from
[Go](https://go.dev/doc/install), then open a new terminal and check:

```sh
node --version
python3 --version
go version
```

On Windows check `python --version`: the authoring tool invokes **`python`**
there, and **`python3`** on Linux/macOS. A Python launcher available only as `py`
does not satisfy that command name.

For C, download the wasi-sdk archive matching your development OS and CPU from
[official wasi-sdk releases](https://github.com/WebAssembly/wasi-sdk/releases).
Point the variable at the extracted SDK root, containing `bin` and `share`:

```sh
# Linux/macOS; substitute your actual extraction path.
export WASI_SDK_PATH="$HOME/tools/wasi-sdk-34.0-arm64-macos"
"$WASI_SDK_PATH/bin/clang" --version
```

```powershell
# Windows; substitute your actual extraction path.
$env:WASI_SDK_PATH = 'C:\tools\wasi-sdk'
& "$env:WASI_SDK_PATH\bin\clang.exe" --version
```

A native system C compiler alone is insufficient. Hydra invokes wasi-sdk's
Clang with its WASI sysroot and a reactor execution model. SDK 34 uses the
`wasm32-wasip1` target spelling; see the [official SDK README](https://github.com/WebAssembly/wasi-sdk).

First builds may download Cargo dependencies and take substantially longer than
subsequent builds. JavaScript embeds Boa and Python embeds RustPython, so their
modules and compile times can be larger than a small Rust/C resolver. Node and
Python are build drivers; end users do not need those interpreters installed to
run the resulting Wasm plugin.

## Create your first project

### Interactive wizard

Run in a terminal:

```sh
hydra-plugin init
```

The supplied session demonstrates the following input. Blank answers accept the
suggestion:

```text
Create a Hydra plugin (Enter accepts the suggestion)
Name [My plugin]: Plugin test
Plugin ID [example.plugin-test]:
Directory path and name [plugin-test]:
Version [0.1.0]:
Author name []: Javad
Language (go, c, rust, python, nodejs) [rust]: nodejs
Initializing Plugin test (Nodejs)
Created plugin-test
Vendored SDK in plugin-test/.hydra-sdk
Wrote project metadata, manifest, and language sources
Next: hydra-plugin build plugin-test
```

Display names may contain spaces and uppercase letters. The CLI derives a safe
lowercase project name: `Plugin test` becomes `plugin-test`. The display name,
project directory, plugin ID, and output basename are separate concepts.
An explicit directory can differ from the derived project name.

The plugin ID has exactly two components, `publisher.name`, containing lowercase
ASCII letters, digits, and hyphens. Use your own publisher prefix for distributed
plugins. Versions passed to `init` must be semantic versions such as `0.1.0`.
The destination directory must not already exist.

### Scripted initialization

For CI, scripts, or a reproducible example, supply a path and flags:

```sh
hydra-plugin init plugin-test --language nodejs --name "Plugin test" --id example.plugin-test --plugin-version 0.1.0 --author "Javad"
```

This single-line command also works in PowerShell. Replace `nodejs` with `rust`,
`python`, `go`, or `c` to create that language's scaffold. A path alone uses Rust
and derives the display name from the directory basename.

`--interactive` enables prompts even when you provide a path and metadata
flags. Bare `init` requires terminal input; piping answers into a non-terminal
is rejected. Use explicit flags for automation.

## Understand the project files

A JavaScript project starts with:

```text
plugin-test/
├── .hydra-sdk/          vendored SDKs, API sources, and runtime build tooling
├── .gitignore
├── README.md
├── hydra-project.toml   build language and safe project name
├── hydra-plugin.toml    runtime identity, routing, permissions, and settings
└── plugin.js            resolver source
```

After building, it also contains `plugin.wasm` and `plugin-test.hyaplugin`.
Rust has `Cargo.toml` and `src/lib.rs`; Go has `go.mod` and `main.go`; C and Python
have `plugin.c` and `plugin.py` respectively.

**Keep `.hydra-sdk` in version control.** It lets the project build without a
Hydra checkout. The generated ignore file excludes Wasm, archives, and build
outputs. Vendoring SDK sources does not vendor every compiler dependency;
first-use Cargo dependency downloads may still be required.

`hydra-project.toml` chooses the compiler and expected artifact basename.
`hydra-plugin.toml` is the metadata actually shipped to users. Changing one does
not automatically synchronize the other. When releasing a new version, update
the runtime manifest and the corresponding project/Cargo version metadata.
Do not rename the safe project name without also keeping Rust's Cargo package
name consistent with the module filename the build tool expects.

## Write a resolver

### JavaScript

The generated `plugin.js` is already a working pass-through resolver:

```javascript
function resolve(request) {
  const settings = hydra.settings();
  return hydra.file(request.url, settings.title || "JavaScript example");
}
```

`hydra` is injected by the Wasm runtime. `hydra.file` creates a one-file plan;
it does not fetch the URL itself. Define synchronous functions: an asynchronous
Node application is not the guest interface.

For a fixed downloadable asset, change the returned URL and grant its host in
`permissions.sources`. For a service that requires discovery, use Hydra's
policy-checked host calls to fetch metadata, parse it, and return source URLs.

To decline an address from `resolve`, return the string `"not_claimed"`. For
multiple tracks, return an object with the shared API's plan shape:

```javascript
function resolve(request) {
  return {
    plan: {
      id: "asset",
      title: "Example asset",
      tracks: [{
        id: "file",
        kind: "file",
        sources: [{url: request.url}],
        default: true
      }]
    }
  };
}
```

JavaScript runs in Boa inside Wasm. There is no Node `require`, `fs`, `net`,
`child_process`, npm native addon support, or browser DOM. Bundle source into the
entry file and use `hydra.settings()`, `hydra.prompt(form)`,
`hydra.log(level, message)`, `hydra.exec(program, args)`, or
`hydra.call(name, request)` for host interaction.

### Python

The generated `plugin.py` uses the same host interface:

```python
def resolve(request):
    settings = hydra.settings()
    return hydra.file(request["url"], settings.get("title", "Python example"))
```

Return `"not_claimed"` to decline, or a dictionary containing `"plan"` for a
custom plan. Python runs in RustPython inside Wasm. It has builtins and the
interpreter's built-in modules, rather than the full CPython standard library.
Installing a pip package on the development computer does not make it available
inside the guest; CPython extensions are unavailable. Bundle suitable pure
source into the entry file.

### Rust

The initialized Rust source uses the vendored SDK and exports the guest ABI:

```rust
use hya_plugin_sdk::{Host, Plan, Plugin, Resolve, ResolveRequest, Result, Track};

#[derive(Default)]
struct Resolver;

impl Plugin for Resolver {
    fn resolve(&mut self, host: &Host, req: ResolveRequest) -> Result<Resolve> {
        let _settings = host.settings()?;
        Ok(Resolve::Plan(Plan::single(
            "Download",
            Track::file("file", req.url),
        )))
    }
}

hya_plugin_sdk::export!(Resolver);
```

`Plugin` supplies default implementations for optional hooks. Return
`Resolve::NotClaimed` to decline. Use typed API structures instead of constructing
JSON strings. The scaffold sets `crate-type = ["cdylib"]` and depends on the
SDK path inside `.hydra-sdk`.

### Go

Start from generated `main.go`. It contains `//go:wasmexport` wrappers for
`hydra_api`, `hydra_alloc`, and `hydra_call`, plus a dispatcher for `hooks`,
`check`, and `resolve`. Keep those exports. Edit the `resolve` branch to decode
the request and return a plan. `hydra.Host` marshals requests and reports host
errors; use `encoding/json` rather than hand-built JSON.

The CLI sets `GOOS=wasip1`, `GOARCH=wasm`, and invokes:

```sh
go build -buildmode=c-shared -o plugin.wasm .
```

You do not need to export those variables yourself when using `hydra-plugin
build`. The generated module replaces `hydra.local/sdk` with the vendored Go SDK.

### C

Start from generated `plugin.c` and implement
`hydra_dispatch(hydra_bytes method, hydra_bytes request)`. Buffers are
length-delimited UTF-8 JSON. `hydra_host_call_json` returns an owned buffer that
must be released with `free`; inspect its JSON error envelope before using it.

The generated C example returns a **fixed** `https://example.com/file` source.
It does not parse and echo the incoming URL as the other templates do. For a
dynamic resolver, add a suitable JSON parser and construct properly escaped
responses. Never interpolate raw URLs or user input into JSON strings.

The build links `.hydra-sdk/plugins/sdk/c/hydra.c` with your entry file. Keep the
SDK's ABI wrappers and use the WASI compiler, not a native desktop target.

### Host calls for discovery and state

The generic host call takes a method name and a JSON request. Useful methods
include:

| Method | Request shape | Response/use |
| --- | --- | --- |
| `http` | `{url, method?, headers?, body_b64?}` | `{status, url, headers, body_b64}`; body bytes are base64 |
| `platform` | `{}` | Host OS/architecture for choosing a native backend |
| `storage_get` | `{key}` | `{value_b64}`; absent values are null |
| `storage_set` | `{key, value_b64}` | Persist bounded plugin state |
| `data_read` | `{path}` | `{data_b64}` from permitted relative plugin data |
| `data_write` | `{path, data_b64}` | Write permitted relative plugin data |
| `progress` | `{done, total?, note?}` | Report progress to the host |

For example, `hydra.call("http", {url: "https://api.example.com/metadata"})`
in JavaScript performs a GET after the corresponding HTTP permission is granted.
Check the returned status and decode `body_b64` with facilities supported by your
guest runtime before parsing JSON. In Python the equivalent request is
`hydra.call("http", {"url": "https://api.example.com/metadata"})`; Rust can use
`Host::call` with typed request/response structures. This is an interface example,
not a tested request against a live metadata service.

Host HTTP applies policy to redirects as well as the initial URL and guards
private network destinations. Declaring an HTTP host is not a general bypass for
local network requests. The local-server walkthrough returns a source for Hydra
to download; it does not invoke guest host HTTP against loopback.

For managed backend installation, `program_install` accepts `{program, url,
sha256}`. It requires HTTPS, an expected SHA256, data access, execution from data,
a declared executable, and HTTP grants. The downloaded program is pinned, and
replacement requires renewed approval. Start with a resolver that needs no
external backend unless your use case requires one.

### Plans and optional hooks

Keep plan and track IDs stable when refreshing expiring source URLs. The default
refresh re-runs resolution and rejects changed plan identities or missing
selected tracks. Titles may change independently of identity.

Track kinds are `file`, `video`, `audio`, and `subtitle`. Sources contain a URL
and can carry priority and connection limits. Tracks can carry headers, sizes,
digests, codecs, languages, quality information, and expiry timestamps. For
video/audio assembly, the shared API also has `assemble = "mux"`.

For collections, use `plan.entries` with unique item IDs, HTTP(S) URLs, and
optional titles; `tracks` must be empty. The host accepts at most 512 items and
resolves selected URLs again when their jobs start.

Optional hooks include `check` for prerequisites, `refresh` for expired sources,
`enqueue` to allow/refuse queuing, `process` to transform a completed file, and
`complete` for completion notification. Declare implemented hooks in the
manifest. Processing uses an isolated copy, requires `data` permission, and must
write the supplied relative output path; the host validates the result before
atomically replacing the completed file.

## Configure claims, permissions, and settings

The initialized manifest is close to this:

```toml
id = "example.plugin-test"
name = "Plugin test"
version = "0.1.0"
author = "Javad"
api = 1
module = "plugin.wasm"
hooks = ["resolve", "check"]
claims = ["https://example.com/*"]

[permissions]
sources = ["example.com"]
```

Useful optional top-level metadata includes `license`, `homepage`, `min_hydra`,
`welcome`, and `memory_mb`. Put top-level fields **before** `[permissions]`;
otherwise TOML places them in that table. `welcome` is plain text shown after
installation and retained in plugin information. Default guest memory is 64 MiB;
valid manifest values are 1–256 MiB. `module` must be a bare filename.

### Claims route requests; permissions authorize actions

| Field | Meaning | Example |
| --- | --- | --- |
| `claims` | Input URLs Hydra should offer to the plugin | `https://example.com/watch*` |
| `permissions.http` | Hosts the plugin can request through host HTTP | `api.example.com` |
| `permissions.sources` | Hosts allowed in returned download sources | `cdn.example.com` |
| `permissions.cookies` | Hosts for separately consented cookie use | `example.com` |
| `permissions.data` | Access to plugin data files | `true` |
| `permissions.exec` | Approved program names and argument templates | See below |
| `permissions.exec_from_data` | Execution of approved programs from plugin data | `true` |

Claims contain a scheme and path. Permission host patterns contain **neither**.
A plugin can claim a webpage on `example.com`, request discovery metadata from
`api.example.com`, and return a download on `cdn.example.com`; these require
separate declarations. Claims alone do not grant network access.

`*.example.com` matches subdomains, **not** `example.com` itself. List both if
needed. A portless pattern matches every port; use `host:8443` to restrict a
port. `*://…` claims HTTP and HTTPS, while `https://…` claims only HTTPS. Matching
includes the URL query string and ignores the fragment. IPv6 host matching is
not supported in API 1.

Remove the generated `exec = []` line before adding executable array entries.
An executable grant looks like:

```toml
[[permissions.exec]]
program = "yt-dlp"
args = ["--ignore-config", "--no-plugin-dirs", "--dump-single-json", "--", "*"]
```

Each `*` allows one argument that does not start with `-` in that position; it is not shell expansion.
The guest supplies the actual argument array. Fixed arguments must match the
declared template. This declaration authorizes that template only after user
consent. Program
names cannot be paths. Shells, interpreters, `.cmd`, and `.bat` launchers are
refused. A Windows backend should use an approved native `.exe`. Do not assume
an external executable is installed on every platform; implement `check` and
provide setup instructions. See the host policy documentation for template
substitution rules before designing more complex invocations.

### Add settings

Remove the generated top-level `settings = []` line, then append a settings
array to the manifest. Keeping both produces a TOML duplicate-key error:

```toml
[[settings]]
key = "title"
label = "Download title"
type = "textbox"
default = "My download"
help = "Title shown for the resolved file."
```

The JavaScript and Python scaffolds already read `settings.title`; defining this
field makes its default available. Settings support `textbox`/`text`, `secret`,
`number`, `boolean`/`bool`, `checkbox`, `dropdown`/`choice`, `radio`, and `path`.
Choice/radio fields need an `options` array and a default within those options.
Boolean and checkbox defaults must be TOML booleans rather than strings.
Secret values should be entered through Hydra's secret configuration prompt.

## Build, validate, and pack

```sh
hydra-plugin build plugin-test
hydra-plugin validate plugin-test
hydra-plugin validate plugin-test/plugin-test.hyaplugin
```

`build` compiles the language entry file, writes `plugin.wasm`, validates the
guest contract, and packages it. With no path it builds the current directory.
The default archive is `<safe-project-name>.hyaplugin` **inside the project**.
The command prints its output path.

For an explicit release destination, first create the parent directory:

```sh
mkdir -p dist
hydra-plugin build plugin-test --output dist/plugin-test-0.1.0.hyaplugin
```

PowerShell equivalent:

```powershell
New-Item -ItemType Directory -Force .\dist | Out-Null
hydra-plugin build .\plugin-test --output .\dist\plugin-test-0.1.0.hyaplugin
```

Explicit relative output paths are relative to your invoking shell's working
directory, not automatically to the project directory.

`pack` skips compilation. Use it after building when packaging an existing
module or changing package metadata:

```sh
hydra-plugin pack plugin-test --output dist/plugin-test-0.1.0.hyaplugin
hydra-plugin validate dist/plugin-test-0.1.0.hyaplugin
```

Rebuild after editing source. Packing alone would ship the old Wasm module.
`--output` is a **file path**; it does not add an extension. For example,
`--output plugin-test-signed` creates a file with that exact name, not a folder.
Use `.hyaplugin` explicitly.

Unsigned archive entries are at the ZIP root:

```text
SHA256SUMS
hydra-plugin.toml
plugin.wasm
```

The archive format also accepts optional `README.md`, `LICENSE`, and `icon.png`
entries, but the tested CLI packer includes **only the manifest, module, and
checksums**. The scaffold README is not automatically shipped. It does not
bundle your source tree, `hydra-project.toml`, Cargo dependencies, or
`.hydra-sdk`. Do not ZIP the entire project yourself; nested directories and
unexpected entries are rejected. Custom archive tooling must keep all entries
at the root and include every payload entry in `SHA256SUMS` before signing.

Validation checks manifest rules, claims and permission patterns, checksums and
publisher signatures for archives, and the Wasm imports, exports, memory bounds,
and API contract. It instantiates the guest sufficiently to validate the ABI,
with no granted host capabilities; it does not run the resolver. An unpacked
development directory is reported as `Unsigned` even if signature files were
extracted into it. Validate the archive to verify a publisher signature.

Relevant API 1 caps include a 16 MiB archive, 16 MiB Wasm module, 64 MiB total
unpacked contents, 64 KiB manifest, 256 KiB icon, and 16 archive entries. Guests
also have fuel/time budgets. Persistent data is limited to 256 MiB, storage to
1 MiB total and 64 KiB per value. Embedded interpreters share those limits.

## Sign a release

Checksums detect changed bytes, but anyone can regenerate them. A verified
publisher signature proves that the package was signed by the corresponding
private key. An author string is display metadata, not publisher authentication.
A verified signature does not automatically grant permissions or establish that
you trust a publisher; compare its public key/fingerprint through a trusted
channel.

### Generate your own publisher keys

Install Minisign using its [official installation instructions](https://github.com/jedisct1/minisign#installation),
then generate a key pair once:

```sh
minisign -G -p publisher.pub -s publisher.key
```

The default is a password-protected private key. Keep `publisher.key` outside
your project and out of version control; distribute `publisher.pub`. Reuse your
publisher identity for subsequent releases. You do not need Hydra's official
private key to publish your own plugin.

For disposable local tests only, `minisign -G -W -p publisher.pub -s publisher.key`
generates an unencrypted key. The tests in this guide used temporary test keys.
`hydra-plugin sign` implements signing natively; Minisign is needed for key
creation or independent verification, not for running the sign command itself.

### Sign an unsigned archive

For an unencrypted key:

```sh
hydra-plugin sign plugin-test/plugin-test.hyaplugin --secret-key publisher.key --public-key publisher.pub --output plugin-test-signed.hyaplugin
hydra-plugin validate plugin-test-signed.hyaplugin
```

For an encrypted key, populate an environment variable through your terminal or
secret manager, then refer to its **name**:

```sh
# Bash: read the password without echoing it or storing it in shell history.
read -r -s -p 'Signing key password: ' PLUGIN_KEY_PASSWORD
printf '\n'
export PLUGIN_KEY_PASSWORD
hydra-plugin sign plugin-test/plugin-test.hyaplugin --secret-key publisher.key --public-key publisher.pub --password-env PLUGIN_KEY_PASSWORD --output plugin-test-signed.hyaplugin
unset PLUGIN_KEY_PASSWORD
```

The password-input snippet above is for Bash. With macOS's default zsh:

```sh
read -r -s 'PLUGIN_KEY_PASSWORD?Signing key password: '
printf '\n'
export PLUGIN_KEY_PASSWORD
hydra-plugin sign plugin-test/plugin-test.hyaplugin --secret-key publisher.key --public-key publisher.pub --password-env PLUGIN_KEY_PASSWORD --output plugin-test-signed.hyaplugin
unset PLUGIN_KEY_PASSWORD
```

PowerShell:

```powershell
$credential = Get-Credential -UserName 'plugin-publisher' -Message 'Enter the signing key password'
$env:PLUGIN_KEY_PASSWORD = $credential.GetNetworkCredential().Password
try {
    hydra-plugin sign .\plugin-test\plugin-test.hyaplugin --secret-key .\publisher.key --public-key .\publisher.pub --password-env PLUGIN_KEY_PASSWORD --output .\plugin-test-signed.hyaplugin
} finally {
    Remove-Item Env:PLUGIN_KEY_PASSWORD
}
```

For CI, use a secret variable containing the **complete Minisign private-key
file**, including its comment and encoded key lines:

```sh
hydra-plugin sign plugin-test/plugin-test.hyaplugin --key-env HYDRA_PLUGIN_SIGNING_KEY --public-key publisher.pub --output plugin-test-signed.hyaplugin
```

`--key-env` takes the variable name, not the key text or a file path. Use exactly
one key source, `--secret-key` or `--key-env`. Add `--password-env` if that key is
encrypted. Avoid putting key/password values in arguments or diagnostic logs.

The input must be an already-built unsigned archive; output must differ from
input. The public key must match the private key. Signing inserts
`publisher_key`, regenerates checksums, signs `SHA256SUMS`, verifies the result,
and writes a signed archive containing `SHA256SUMS.minisig`. Successful
validation reports `Verified { fingerprint: "…" }`.

For changed releases, build a fresh unsigned archive and sign it again.
Re-signing an already signed archive is rejected. Do not edit signed contents or
run `pack` on an extracted signed package; the packer refuses `publisher_key`.

## Run and debug in Hydra

Install the separate Hydra CLI for these commands. Check its version and plugin
help; these commands are not subcommands of `hydra-plugin`:

```sh
hydra --version
hydra plugin --help
hydra plugin inspect plugin-test/plugin-test.hyaplugin
hydra plugin test plugin-test --url https://example.com/file
```

**`hydra plugin test` executes your plugin with declared capabilities, including
approved process execution.** Use it for your own development plugin after
reviewing the manifest. This differs from capability-free authoring validation.

Test in an isolated Hydra profile so installation does not affect your normal
configuration:

```sh
export HYDRA_CONFIG_DIR="$PWD/.hydra-plugin-test-profile"
```

```powershell
$env:HYDRA_CONFIG_DIR = Join-Path $PWD '.hydra-plugin-test-profile'
```

Then inspect and install the package, accepting the permissions you reviewed:

```sh
hydra plugin inspect plugin-test/plugin-test.hyaplugin
hydra plugin install plugin-test/plugin-test.hyaplugin --accept-permissions
hydra plugin list
hydra plugin info example.plugin-test
hydra plugin check example.plugin-test
hydra plugin resolve https://example.com/file
hydra plugin logs example.plugin-test
```

A script without terminal consent fails if permissions have not been accepted.
For machine-readable results use `hydra plugin list --json` and
`hydra plugin info example.plugin-test --json`.

After adding the `title` setting shown above:

```sh
hydra plugin set example.plugin-test title "My download"
hydra plugin resolve https://example.com/file
```

For a declared secret field, use
`hydra plugin config example.plugin-test --secret FIELD_KEY`; do not supply
secret values as ordinary command-line settings.

Useful lifecycle commands:

```sh
hydra plugin disable example.plugin-test
hydra plugin enable example.plugin-test
hydra plugin remove example.plugin-test
```

Inspect `hydra plugin grant --help`, `revoke --help`, `rollback --help`, and
`clear-session --help` for permission management, previous releases, and session
cleanup. A publisher change during an upgrade can require explicit
`--accept-publisher-change`; review the reported identities before using it.

To leave the isolated profile, use `unset HYDRA_CONFIG_DIR` on Linux/macOS or
`Remove-Item Env:HYDRA_CONFIG_DIR` in PowerShell. Add the test profile directory
to your project's ignore file if you created it in your checkout.

## Test an actual download locally

This JavaScript scenario avoids relying on the contents or availability of a
public website. It resolves an example URL into a file served by your computer.
Use two terminals in the same scratch working directory.

1. Create a Node.js scaffold:

   ```sh
   hydra-plugin init local-demo --language nodejs --id example.local-demo --author "Your name"
   ```

2. Replace `local-demo/plugin.js` with:

   ```javascript
   function resolve(request) {
     return hydra.file("http://127.0.0.1:8765/payload.txt", "Local demo");
   }
   ```

3. In `local-demo/hydra-plugin.toml`, keep the claim
   `https://example.com/*` and change `permissions.sources` to `["127.0.0.1:8765"]`.
   The claim is the input URL; the source permission is the returned URL's host.
   This example does not call host HTTP from the guest and needs no `http` grant.

4. Create a server directory containing `payload.txt`. On Linux/macOS:

   ```sh
   mkdir -p server
   printf 'Hydra local plugin payload\n' > server/payload.txt
   ```

   In PowerShell:

   ```powershell
   New-Item -ItemType Directory -Force .\server | Out-Null
   Set-Content .\server\payload.txt 'Hydra local plugin payload' -Encoding utf8
   ```

   In the first terminal run:

   ```sh
   python3 -m http.server 8765 --bind 127.0.0.1 --directory server
   ```

   On Windows substitute `python`. Keep the server running.

5. In the second terminal set the isolated profile as described above, then:

   ```sh
   hydra-plugin build local-demo
   hydra-plugin validate local-demo/local-demo.hyaplugin
   hydra plugin inspect local-demo/local-demo.hyaplugin
   hydra plugin install local-demo/local-demo.hyaplugin --accept-permissions
   hydra plugin resolve https://example.com/file
   hydra --no-proxy -O downloaded.txt https://example.com/file
   ```

6. Compare bytes, rather than merely checking that an output file exists:

   ```sh
   cmp server/payload.txt downloaded.txt
   ```

   PowerShell equivalent:

   ```powershell
   (Get-FileHash .\server\payload.txt).Hash -eq (Get-FileHash .\downloaded.txt).Hash
   ```

7. Remove the test plugin with `hydra plugin remove example.local-demo`, clear
   the profile variable, and stop the server with Ctrl+C.

The recorded tests below include both an executable local-server scenario and
byte-for-byte verification. The port 8765 recipe is an adaptation for manual
use; automated tests use an available ephemeral port.

## Troubleshooting

| Symptom | Explanation and fix |
| --- | --- |
| `--public-key` required | Signing always needs the corresponding Minisign public-key file. Pass `--public-key publisher.pub`. |
| `sign requires an unsigned .hyaplugin archive, not a development directory` | Pass `plugin-test/plugin-test.hyaplugin`, not `plugin-test`. Build first. |
| `read private-key file` / OS error 2 | The key file does not exist at that path. An official public key cannot create its private key. Generate your own pair or locate your existing private key. |
| `plugin.wasm: No such file or directory` | Run `build` before `validate` or `pack` on a fresh project. |
| `project directory must not already exist` | `init` refuses to overwrite. Choose a new directory; edit existing projects directly. |
| `interactive init requires a terminal` | Use a terminal for the wizard, or pass a directory and flags for scripts. |
| `could not run cargo/node/python3/python/go` | Install the language prerequisites and ensure that executable is on PATH in the launching terminal. |
| Missing `wasm32-wasip1` Rust target | Run `rustup target add wasm32-wasip1` for the Rust toolchain actually used by Cargo. |
| `set WASI_SDK_PATH to the wasi-sdk directory` | Set it to the extracted SDK root, not `bin` or a native Clang installation. |
| Output creation fails | Use a filename and create its parent directory first; `build`/`pack` do not create output parents (`sign` does). |
| A signed archive validates as `Unsigned` after extraction | Development directory loading does not authenticate signatures. Validate the `.hyaplugin` archive. |
| Signing reports a key mismatch | Use public and private keys from the same generated pair. |
| Encrypted key cannot unlock | Supply `--password-env NAME`; ensure NAME exists in the tool's environment and contains the correct password. |
| Already-signed input rejected | Rebuild or repack your unsigned development project, then sign that new archive. |
| Edited package fails checksums/signature | Rebuild and sign changed contents. Regenerating checksums alone cannot replace a publisher signature. |
| Plugin is valid but does not claim a URL | Check scheme, host, path/query, whether the plugin is enabled, and resolution order. Root domains and `*.` subdomains are distinct. |
| Returned source rejected | Add its host to `permissions.sources`, rebuild, and review/accept the updated permissions. |
| JavaScript has no `require`, Python import fails | These are embedded Wasm interpreters, not desktop Node/CPython processes. Use supported source and Hydra host calls. |
| External backend missing | Implement/run `check`, install the correct native backend, and review its executable grant. |
| Python build fails on older Rust | The embedded Python runtime needs Rust 1.95+ for this SDK. |
| Resolve fails despite successful validation | Validation is structural. Run `hydra plugin test`, inspect logs, and test the backend and returned plan. |

For the supplied signing attempt, the corrected **shape** is:

```sh
hydra-plugin sign plugin-test/plugin-test.hyaplugin --public-key /actual/path/publisher.pub --secret-key /actual/path/publisher.key --output plugin-test-signed.hyaplugin
```

The key paths are placeholders. Both files must exist and match; do not substitute
Hydra's official public key when signing with your own private key.

## Command reference

| Command | Purpose | Important arguments |
| --- | --- | --- |
| `init [PATH]` | Create a new project and vendor SDK sources | `--language`, `--name`, `--id`, `--plugin-version`, `--author`, `--interactive` |
| `build [PATH]` | Compile, validate, and package | PATH defaults to `.`; optional `-o`/`--output` |
| `pack PATH --output FILE` | Validate and package an already compiled directory | Output required; compilation skipped |
| `sign PATH --public-key FILE --output FILE` | Sign an unsigned archive and verify its signature | Exactly one of `--secret-key FILE` / `--key-env NAME`; optional `--password-env NAME` |
| `validate PATH` | Check an archive or development directory | No permission grants; no resolver execution |
| `help [COMMAND]` | Display command help | Also `COMMAND --help` |

Top-level `-h`/`--help` and `-V`/`--version` are supported. All subcommand help
was executed while preparing this page. Commands return a nonzero exit status
on failure; automation should check that status before publishing an artifact.

## Recorded executable tests

Test results and exact transcripts are in [Plugin authoring test results](Plugin-Authoring-Test-Results.md).
Those results distinguish passing builds, expected rejections, and any failed
builds. They also record actual module/package sizes, signing checks, runtime
behavior, and the repository validation gate. Build times describe this machine
and cache state, rather than a performance promise.

## Further reading

- [Vendored SDK guide](../../plugins/sdk/README.md): language constraints and host capabilities.
- [Rust SDK](../../crates/hydra-plugin-sdk/README.md): typed guest API.
- [Authoring CLI](../../crates/hydra-plugin-cli/README.md): scaffolding and package signing.
- [Plugin host](../../crates/hydra-plugin/README.md), [host calls](../../crates/hydra-plugin/src/host.rs), and [plan validation](../../crates/hydra-plugin/src/accept.rs): implemented capability and plan rules.
- [Plugin E2E guide](../testing/plugin-cli-e2e.md): executable regression scenarios.
- [Hydra releases](https://github.com/ja7ad/hydra/releases): platform archives.
- [WASI SDK](https://github.com/WebAssembly/wasi-sdk): C/Wasm toolchain.
- [Minisign](https://github.com/jedisct1/minisign): publisher keys and independent verification.
