---
title: "Overview"
description: How I use Ansible and chezmoi to rebuild my macOS workstation on Apple silicon and my Ubuntu ARM64 integration environment.
template: splash
editUrl: https://github.com/shmileee/dotfiles/edit/master/docs/content/index.md
---

<section class="hero">
  <h1>A workstation I can rebuild.<span class="hero-cursor" aria-hidden="true"></span></h1>
  <p class="hero-copy">I use this repository to rebuild my workstation on macOS with Apple silicon and to set up my Ubuntu ARM64 test environment. Ansible configures the system, and chezmoi installs my dotfiles.</p>
  <div class="hero-actions">
    <a class="primary-link" href="/dotfiles/setup/">Read the setup guide →</a>
    <a class="secondary-link" href="https://github.com/shmileee/dotfiles">Browse the repository ↗</a>
  </div>
  <dl class="hero-signals">
    <div><dt>Targets</dt><dd>macOS + Ubuntu (ARM64)</dd></div>
    <div><dt>Automation</dt><dd>Ansible</dd></div>
    <div><dt>Dotfiles</dt><dd>chezmoi</dd></div>
  </dl>
</section>

<section class="context-help-source" hidden data-search-exclude data-pagefind-ignore>
<button class="context-help-trigger" type="button" aria-label="Open quick context" aria-controls="context-help" aria-haspopup="dialog" title="Quick context" data-context-open data-context-ui><span aria-hidden="true">?</span></button>
<dialog class="context-help" id="context-help" aria-labelledby="context-help-title" data-context-dialog data-context-ui>
<div class="context-help__panel">
<header class="context-help__header">
  <div><p>Quick context</p><h2 id="context-help-title" data-search-exclude>Terms used on this page</h2></div>
  <button type="button" aria-label="Close quick context" data-context-close><svg viewBox="0 0 16 16" aria-hidden="true" focusable="false"><path d="m4 4 8 8m0-8-8 8" /></svg></button>
</header>
<dl class="context-help__terms">
  <div><dt>Dotfiles</dt><dd>Configuration files that control how command-line tools and applications behave.</dd></div>
  <div><dt>Ansible</dt><dd>An automation tool that installs software and configures the system in a repeatable sequence.</dd></div>
  <div><dt>chezmoi</dt><dd>A tool that renders and installs configuration files in your home directory.</dd></div>
  <div><dt>Role</dt><dd>A group of Ansible tasks that configure one tool or part of the system.</dd></div>
  <div><dt>Homebrew</dt><dd>A package manager used here to install command-line tools and macOS applications.</dd></div>
</dl>
</div>
</dialog>
</section>

<section class="surface-grid">
<div>

## What it builds

I work mainly in the terminal, using fish, tmux, Alacritty, Neovim, mise, Git,
and a set of command-line utilities. On macOS, the playbook also installs
desktop applications and applies my preferred system settings.

</div>
<aside>

### Before you run it

This is a personal configuration. The playbook changes the login shell, applies
dotfiles with `--force`, and modifies macOS preferences.

[Review the setup guide first →](/dotfiles/setup/)

</aside>
</section>

## How the pieces fit together

<ol class="steps">
  <li>
    <span>01</span>
    <div>
      <strong>Bootstrap</strong>
      <p>The POSIX shell script <a class="path-token" href="https://github.com/shmileee/dotfiles/blob/master/bootstrap/setup.sh"><code>bootstrap/setup.sh</code></a> checks the platform and starts a temporary Ansible controller using the versions pinned in the repository.</p>
    </div>
  </li>
  <li>
    <span>02</span>
    <div>
      <strong>Install prerequisites</strong>
      <p>On Ubuntu, Ansible installs the required system packages first. On both platforms, it creates a persistent checkout of the repository and installs Homebrew.</p>
    </div>
  </li>
  <li>
    <span>03</span>
    <div>
      <strong>Configure the workstation</strong>
      <p>Ansible roles install packages and applications, apply dotfiles, and configure fish, mise, Neovim, Rancher Desktop, tmux, and system defaults.</p>
    </div>
  </li>
  <li>
    <span>04</span>
    <div>
      <strong>Prepare for updates</strong>
      <p>The final role sets up the runtime that <code>mise run reconcile</code> uses for future updates.</p>
    </div>
  </li>
</ol>

<aside>
  <strong>Supported platforms</strong>
  <p>macOS on Apple silicon and Ubuntu on ARM64.</p>
</aside>

## Choose what you need

<div class="surface-grid">
  <a href="/dotfiles/setup/">
    <span>01 · Start here</span>
    <strong>Set up or customize a machine</strong>
    <p>Review the changes, choose an installation path, and learn how to reapply the configuration.</p>
  </a>
  <a href="/dotfiles/shortcuts/">
    <span>02 · Reference</span>
    <strong>Find a keyboard shortcut</strong>
    <p>Look up bindings for macOS, Alacritty, fish, tmux, and Neovim.</p>
  </a>
</div>

## Design principles

<dl class="surface-grid">
  <div><dt>Repeatable setup</dt><dd>Repeated runs should converge on the same state.</dd></div>
  <div><dt>Visible configuration</dt><dd>Package lists, roles, and managed files stay in the repository.</dd></div>
  <div><dt>Portable where practical</dt><dd>The two platforms share a common configuration. The roles spell out where macOS and Ubuntu differ.</dd></div>
  <div><dt>Personal by design</dt><dd>I maintain these settings for my own day-to-day work.</dd></div>
</dl>
