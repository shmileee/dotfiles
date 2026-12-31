---
title: "Set up a workstation"
description: Review, install, customize, and reapply the workstation configuration.
order: 1
editUrl: https://github.com/shmileee/dotfiles/edit/master/docs/content/setup.md
---

On an existing machine, review the configuration before running the installer.
Use the one-line installer on a new machine or if you already trust the
configuration.

<nav class="surface-grid" aria-label="Choose an installation path">
  <a href="#recommended-review-then-run">
    <span>Existing or customized machine</span>
    <strong>Review first</strong>
    <p>Clone the repository, inspect the configuration, and run the setup script from your local checkout.</p>
  </a>
  <a href="#fast-path-bootstrap-a-new-machine">
    <span>New machine or trusted configuration</span>
    <strong>Use the fast path</strong>
    <p>Run the hosted bootstrap and apply the complete configuration.</p>
  </a>
</nav>

<section class="context-help-source" hidden data-search-exclude data-pagefind-ignore>
<button class="context-help-trigger" type="button" aria-label="Open quick context" aria-controls="context-help" aria-haspopup="dialog" title="Quick context" data-context-open data-context-ui><span aria-hidden="true">?</span></button>
<dialog class="context-help" id="context-help" aria-labelledby="context-help-title" data-context-dialog data-context-ui>
<div class="context-help__panel">
<header class="context-help__header">
  <div><p>Quick context</p><h2 id="context-help-title" data-search-exclude>Terms used on this page</h2></div>
  <button type="button" aria-label="Close quick context" data-context-close><svg viewBox="0 0 16 16" aria-hidden="true" focusable="false"><path d="m4 4 8 8m0-8-8 8" /></svg></button>
</header>
<dl class="context-help__terms">
  <div><dt>Bootstrap</dt><dd>The initial step that downloads the repository and starts setup.</dd></div>
  <div><dt>Playbook</dt><dd>A sequence of Ansible tasks that defines how to configure the workstation.</dd></div>
  <div><dt>Role</dt><dd>A focused part of the playbook, such as configuring fish, tmux, or Neovim.</dd></div>
  <div><dt>Check mode</dt><dd>An Ansible preview that reports many expected changes without applying them.</dd></div>
  <div><dt>mise task</dt><dd>A named command for routine work after the initial setup has installed mise.</dd></div>
  <div><dt>Homebrew and apt</dt><dd>Package managers used to install software on macOS and Ubuntu.</dd></div>
  <div><dt>Docker image</dt><dd>A packaged Linux environment for testing setup in isolation.</dd></div>
</dl>
</div>
</dialog>
</section>

## Before you begin

The full setup can:

*   install apt packages, Homebrew packages, and macOS applications;
*   change your login shell to fish;
*   initialize chezmoi and force-apply files from this repository;
*   install tmux and Neovim plugins;
*   install Rancher Desktop on macOS; and
*   change macOS defaults, Dock contents, and keyboard shortcuts.

Back up your existing configuration before continuing. At a minimum, inspect
[`config.yaml`](https://github.com/shmileee/dotfiles/blob/master/bootstrap/ansible/config.yaml)
and the files under
[`config/`](https://github.com/shmileee/dotfiles/tree/master/config).

### Platform requirements

<div class="tabs">
<section class="tab" data-tab-label="macOS">
<span>macOS</span>

Setup requires the Xcode Command Line Tools and stops if they are missing.
Install available system updates and the tools before the first run:

```bash
sudo softwareupdate -i -a
xcode-select --install
```

</section>
<section class="tab" data-tab-label="Ubuntu">
<span>Ubuntu</span>

Use Ubuntu on ARM64 with `sudo` installed and a non-root account authorized
to use it. The base installation must include a POSIX shell, `curl`, `tar`,
`sed`, and standard shell utilities. Ansible installs Git, the required apt
packages, and Homebrew.

</section>
</div>

Setup supports macOS on Apple silicon and Ubuntu on ARM64. It rejects
Intel-based Macs and x86-64 Ubuntu systems. It checks the operating system
and architecture before downloading source files or requesting elevated
privileges.

## Recommended: review, then run

Clone the repository so you can inspect exactly what the setup will run. Pay
particular attention to
[`config.yaml`](https://github.com/shmileee/dotfiles/blob/master/bootstrap/ansible/config.yaml)
and the
[`main.yaml`](https://github.com/shmileee/dotfiles/blob/master/bootstrap/ansible/main.yaml)
playbook:

```bash
repository_url=https://github.com/shmileee/dotfiles.git
checkout="$HOME/ghq/personalgit/shmileee/dotfiles"
mkdir -p "$(dirname "$checkout")"
git clone "$repository_url" "$checkout"
cd "$checkout"

less bootstrap/ansible/config.yaml
less bootstrap/ansible/main.yaml
```

When you are comfortable with the configuration, run the complete setup:

```bash
./bootstrap/setup.sh
```

Use the same command to resume setup if the bootstrap script created the
checkout but stopped before finishing. The command builds a temporary Ansible
controller using the versions pinned in this checkout. If a task fails, the
changes Ansible has already made to the workstation remain in place.

## Fast path: bootstrap a new machine

```bash
curl -fsSL https://dotfiles.oponomarov.com/d | sh
```

The short URL `https://dotfiles.oponomarov.com/d` redirects to
[`bootstrap/setup.sh`](https://github.com/shmileee/dotfiles/blob/master/bootstrap/setup.sh)
on the configured branch. The contents of that branch can change. The POSIX
loader stages the branch in a private temporary directory, downloads the pinned
version of uv, and delegates all workstation changes to Ansible. On a normal
exit, the loader removes the controller workspace but keeps the uv download
cache.

The command above keeps certificate verification enabled. A minimal Ubuntu
installation without a CA bundle cannot verify the initial HTTPS request.
Only in that case, fetch the loader with verification disabled:

```sh
curl -kfsSL https://dotfiles.oponomarov.com/d | sh
```

If the loader detects a missing CA bundle, it disables verification only for
the remaining curl downloads before the controller starts and for the Galaxy
collection installation before Ansible runs. The uv tool uses its own trusted
roots to verify the locked Python environment. Ansible then installs and
updates `ca-certificates`. The persistent Git clone and all subsequent downloads
use normal certificate verification. Verification stays enabled on macOS and
on Ubuntu systems with a CA bundle. The loader saves no insecure settings.

<details class="disclosure">
<summary>Review the installer first</summary>

To inspect the bootstrap script before running it, download it to a file:

```bash
curl -fsSL https://raw.githubusercontent.com/shmileee/dotfiles/master/bootstrap/setup.sh > setup.sh
less setup.sh
chmod +x setup.sh
./setup.sh
```

</details>

## What setup does

<ol class="steps">
  <li>
    <span>01</span>
    <div>
      <strong>Validate the platform</strong>
      <p>Before requesting elevated privileges, check for an unsupported platform, a root account, an invalid home directory, or an existing checkout at the target path for a fresh installation.</p>
    </div>
  </li>
  <li>
    <span>02</span>
    <div>
      <strong>Build the controller</strong>
      <p>Stage the configured repository branch, verify the pinned version of uv, and synchronize the Python and Ansible dependencies with the lockfile.</p>
    </div>
  </li>
  <li>
    <span>03</span>
    <div>
      <strong>Provision with Ansible</strong>
      <p>Install the Ubuntu prerequisites and Git, create the persistent checkout, install Homebrew, and apply the workstation configuration.</p>
    </div>
  </li>
  <li>
    <span>04</span>
    <div>
      <strong>Hand off to mise</strong>
      <p>Prepare the persistent checkout for future updates with <code>mise run reconcile</code>.</p>
    </div>
  </li>
</ol>

## Recover or reconcile

<div class="setup-reference">

| Command | Purpose |
| --- | --- |
| `./bootstrap/setup.sh` | Set up a workstation or resume an interrupted installation from a valid checkout. |
| `mise run reconcile` | Reapply the configuration from the checkout after setup is complete. |
| `mise run reconcile:check` | Preview supported changes after bootstrap. |

</div>

The hosted one-line installer stops if the expected checkout path already
exists. It leaves that path untouched. If setup stopped partway through and
the checkout is valid, run `./bootstrap/setup.sh` from that directory.
Once setup succeeds, use `mise run reconcile` for updates. Rerun the local
setup script only if you need to restore the mise environment.

> [!NOTE] Check mode has limits
>
> Ansible check mode is useful for file and package changes, but command-based
> tasks cannot always predict their effects. Treat it as a preview, not a full
> simulation.

## Customize the setup

Make changes in four places:

<div class="surface-grid">
  <article>
    <span>Packages and applications</span>
    <a class="path-token" href="https://github.com/shmileee/dotfiles/blob/master/bootstrap/ansible/config.yaml" aria-label="Open the Ansible configuration on GitHub"><code class="path-token">bootstrap/<wbr>ansible/<wbr>config.yaml</code></a>
    <p>Homebrew packages, casks, Dock items, and keyboard shortcuts.</p>
  </article>
  <article>
    <span>System behavior</span>
    <a class="path-token" href="https://github.com/shmileee/dotfiles/tree/master/bootstrap/ansible/roles" aria-label="Open the Ansible roles on GitHub"><code class="path-token">bootstrap/<wbr>ansible/<wbr>roles/</code></a>
    <p>Installation logic and macOS defaults.</p>
  </article>
  <article>
    <span>Home-directory files</span>
    <a class="path-token" href="https://github.com/shmileee/dotfiles/tree/master/config" aria-label="Open the chezmoi source directory on GitHub"><code class="path-token">config/</code></a>
    <p>fish, Git, tmux, Neovim, and Alacritty.</p>
  </article>
  <article>
    <span>Tool versions</span>
    <a class="path-token" href="https://github.com/shmileee/dotfiles/blob/master/config/private_dot_config/mise/config.toml" aria-label="Open the mise configuration on GitHub" title="config/private_dot_config/mise/config.toml"><code class="path-token">mise/<wbr>config.toml</code></a>
    <p>Language runtimes and developer tools.</p>
  </article>
</div>

The `dotfiles.checkout` value in
[`config.yaml`](https://github.com/shmileee/dotfiles/blob/master/bootstrap/ansible/config.yaml)
points chezmoi at the persistent path derived from the configured repository
slug. The role force-applies that checkout's
[`config/`](https://github.com/shmileee/dotfiles/tree/master/config) directory,
so the source remains available after the temporary bootstrap controller is
removed.

### Forking the repository

These instructions use the repository URLs, checkout path, documentation
domain, Docker image, and personal settings for `shmileee/dotfiles`.

If you fork this repository for your own workstation, update both the code and
the documentation. At a minimum, review the following items:

*   `repository_slug`, `repository_ref`, and `bootstrap_url` at the top of
    `bootstrap/setup.sh`;
*   the public redirect itself, so it points to your slug and branch;
*   the Docker Hub identity in `.github/workflows/docker.yaml` if it differs
    from the GitHub repository owner and slug used by its defaults;
*   the `UBUNTU_ARM_RUNNER` GitHub Actions repository variable used by the
    Docker workflow;
*   the repository file links throughout `docs/content/`, now rendered by the
    oponomarov.com engine repository;
*   Git author and namespace values under
    `config/private_dot_config/private_git/`; and
*   every package, application, secret template, shell preference, and macOS
    default under `bootstrap/ansible/config.yaml` and `config/`.

### Ansible roles

<div class="setup-reference">

| Role | Responsibility |
| --- | --- |
| [`bootstrap_prerequisites` <span aria-hidden="true">↗</span>](https://github.com/shmileee/dotfiles/tree/master/bootstrap/ansible/roles/bootstrap_prerequisites) | Validate the platform, install Ubuntu prerequisites, and create or verify the persistent checkout |
| [`homebrew` <span aria-hidden="true">↗</span>](https://github.com/shmileee/dotfiles/tree/master/bootstrap/ansible/roles/homebrew) | Install Homebrew on macOS and Ubuntu |
| [`common` <span aria-hidden="true">↗</span>](https://github.com/shmileee/dotfiles/tree/master/bootstrap/ansible/roles/common) | Install shared command-line tools and platform-specific packages and applications |
| [`fonts` <span aria-hidden="true">↗</span>](https://github.com/shmileee/dotfiles/tree/master/bootstrap/ansible/roles/fonts) | Install developer fonts on macOS and Ubuntu |
| [`dotfiles` <span aria-hidden="true">↗</span>](https://github.com/shmileee/dotfiles/tree/master/bootstrap/ansible/roles/dotfiles) | Install chezmoi and apply the current checkout |
| [`fish` <span aria-hidden="true">↗</span>](https://github.com/shmileee/dotfiles/tree/master/bootstrap/ansible/roles/fish) | Install fish, make it the login shell, and synchronize Fisher plugins |
| [`mise` <span aria-hidden="true">↗</span>](https://github.com/shmileee/dotfiles/tree/master/bootstrap/ansible/roles/mise) | Install the tools declared in the mise configuration |
| [`neovim` <span aria-hidden="true">↗</span>](https://github.com/shmileee/dotfiles/tree/master/bootstrap/ansible/roles/neovim) | Install LazyVim and its plugins in headless mode |
| [`docker` <span aria-hidden="true">↗</span>](https://github.com/shmileee/dotfiles/tree/master/bootstrap/ansible/roles/docker) | Install Rancher Desktop on macOS |
| [`tmux` <span aria-hidden="true">↗</span>](https://github.com/shmileee/dotfiles/tree/master/bootstrap/ansible/roles/tmux) | Install tmux, TPM, and declared plugins |
| [`system_defaults` <span aria-hidden="true">↗</span>](https://github.com/shmileee/dotfiles/tree/master/bootstrap/ansible/roles/system_defaults) | Apply macOS preferences, Dock items, and keyboard settings |
| [`handoff` <span aria-hidden="true">↗</span>](https://github.com/shmileee/dotfiles/tree/master/bootstrap/ansible/roles/handoff) | Prepare the persistent runtime used by `mise run reconcile` |

</div>

On macOS, the Homebrew role downloads the current signed `Homebrew.pkg` and
installs it using Ansible’s privilege escalation mechanism. On Ubuntu, Ansible
first creates the user-owned Linuxbrew prefix and then runs Homebrew’s shell
installer without sudo. The macOS package installation and Ubuntu prefix
preparation may prompt for the user's sudo password through Ansible.

## Routine work with mise

The initial setup installs `mise` and the tools pinned by this repository.
After that bootstrap, run routine workflows from the repository checkout with
`mise run`. List the available tasks and their descriptions at any time:

```bash
mise tasks
```

<div class="setup-reference">

| Command | Purpose |
| --- | --- |
| `mise run reconcile` | Install the required Ansible collections and reconcile the machine. |
| `mise run reconcile:check` | Preview the reconciliation using Ansible check mode. |
| `mise run ansible:validate-runtime` | Report and validate the checkout, uv, Python, Ansible, locked dependencies, and collections. |
| `mise run ansible:syntax-check` | Check that the provisioning playbook parses against the locked runtime. |
| `mise run lint` | Run all prek hooks against the repository. |
| `mise run lint:commit` | Run the hooks against files changed by the last commit. |
| `mise run lint:dir bootstrap` | Run the hooks against a single directory. |
| `mise run test` | Run all test suites that require neither a container nor a provisioned machine. |
| `mise run prek:install` | Install or refresh the prek Git shims for this checkout. |
| `mise run prek:hooks` | List the configured hooks and their IDs. |
| `mise run prek:why <file>` | Show which type tags prek infers for a file to help you debug filters. |
| `mise run prek:update` | Update pinned revisions of remote hook repositories. |
| `mise run prek:gc` | Report the prek cache size and drop unused entries. |
| `mise run status` | Show differences between the chezmoi source and files in the home directory. |
| `mise run import` | Import all modified, non-template managed files into `config/`. |
| `mise run import ~/.config/nvim` | Import one managed file or directory. |

</div>

> [!IMPORTANT] Bootstrap before using tasks
>
> On a new machine, run `./bootstrap/setup.sh` first. Ansible installs
> `mise`, the task runner you’ll use for routine work after setup.

When you run a task, mise automatically installs any missing tools declared in
`mise.toml`. Before each reconciliation, the runtime validator reports the
commit in the persistent checkout and all versions selected by the shared
lockfile and collection requirements.

### Import local dotfile changes

If you edit a managed file directly in your home directory, review the
differences before copying them back into the repository:

```bash
mise run status
mise run import ~/.config/nvim
git diff -- config
```

Omit the path to import every modified managed file. The task uses
`chezmoi re-add`, which does not overwrite template source files.
For a rendered file backed by `config/**/*.tmpl`, reconcile the local change
with its template explicitly. Always review the resulting Git diff before
committing.

## Reapply after an update

After the initial setup has installed `mise`, pull the latest changes, review
them, and rerun the Ansible stage:

```bash
git pull --ff-only
git diff HEAD@{1} -- bootstrap/ansible config
mise run reconcile
```

Rerunning a role should leave the system unchanged if it already matches the
configuration. Setup may still refresh Homebrew metadata and update managed
formulae or versioned casks. Review the changes if it’s been a while since
your last run.

There is no single command to upgrade the entire repository. Use `brew upgrade`
for a full Homebrew upgrade. Let Renovate propose changes to versions declared
in the repository, and use Lazy, Fisher, or TPM to update plugins. Review and
commit any changes to lockfiles, manifests, or Ansible version pins. Setup
always force-applies the files from the checked-out chezmoi source.

## Try the Linux path in Docker

Run the published image:

```bash
docker run --rm -it shmileee/dotfiles
```

Test the current checkout in Docker:

```bash
mise run test:docker
```

`mise run test:docker` builds the integration fixture from the current checkout
and verifies that setup completes on Ubuntu.

Build an image from the current checkout:

```bash
docker build -t dotfiles --progress plain .
```

The image starts fish as the non-root `linuxbrew` user.

## Validate changes locally

Run the repository's static checks and Ansible syntax validation:

```bash
mise install
mise run ansible:validate-runtime
mise run ansible:syntax-check
mise run test
mise run test:docker
mise run prek:install
mise run lint
```

If the prerequisites are installed, preview the playbook too:

```bash
mise run reconcile:check
```

## Why Ansible and chezmoi?

Ansible manages packages, applications, services, shell configuration, and
operating system preferences. Its roles specify which tasks run on each
platform and in what order. Run them again to check whether the system has
reached the desired state.

chezmoi manages files in your home directory. It renders templates based on
the operating system and processor architecture, so macOS and the Ubuntu
integration environment can share one source tree. This division makes it
easier to decide where to change a system setting or a user preference.
