# Git Productivity Tools

A collection of Git helper scripts for **macOS** and other **Unix-like environments** designed to simplify common development workflows.

The toolkit provides:

- AI-assisted commit message generation (GitHub Copilot or a local LLM)
- AI-assisted commit planning (splitting changes into logical commits)
- Interactive branch cleanup
- Safe pull workflows with automatic stashing
- Commit plan execution

---

# Requirements

These scripts are intended for **macOS** and **Unix/Linux** systems.

They rely on common POSIX shell utilities and are **not supported on Windows** without a Unix compatibility layer (such as WSL).

Required command line tools:

- `bash`
- `git`
- `curl`
- `jq`
- `awk`
- `sed`
- `grep`
- `mktemp`
- `xargs`
- standard Unix utilities (`cat`, `printf`, `trap`, etc.)

Most of these are already installed on macOS.

The only additional dependency usually required is:

```bash
brew install jq
```

---

# Installation

Clone the repository somewhere on your machine.

Example:

```bash
git clone https://github.com/<your-account>/<your-repository>.git
```

The scripts are intended to be available from `~/bin`.

Create the directory if necessary:

```bash
mkdir -p ~/bin
```

Create symbolic links:

```bash
ln -sf <repository>/git-cleanup-branches ~/bin/git-cleanup-branches
ln -sf <repository>/git-pullnow ~/bin/git-pullnow
ln -sf <repository>/git-suggest-local ~/bin/git-suggest-local
ln -sf <repository>/git-suggest-copilot ~/bin/git-suggest-copilot
ln -sf <repository>/git-plan-local ~/bin/git-plan-local
ln -sf <repository>/git-plan-copilot ~/bin/git-plan-copilot
ln -sf <repository>/git-plan-apply ~/bin/git-plan-apply
ln -sf <repository>/git-releasenotes-local ~/bin/git-releasenotes-local
ln -sf <repository>/git-releasenotes-copilot ~/bin/git-releasenotes-copilot
```

Ensure all scripts are executable:

```bash
chmod +x ~/bin/git-*
```

Also make sure `~/bin` is included in your `PATH`.

Example for `~/.zshrc`:

```bash
export PATH="$HOME/bin:$PATH"
```

---

# Git Configuration

Add the following aliases to your `~/.gitconfig`:

```ini
[alias]
    cleanup = "!~/bin/git-cleanup-branches"
    pullnow = "!~/bin/git-pullnow"

    suggest = "!~/bin/git-suggest-local"
    suggest-copilot = "!~/bin/git-suggest-copilot"

    plan = "!~/bin/git-plan-local"
    plan-copilot = "!~/bin/git-plan-copilot"

    plan-apply = "!~/bin/git-plan-apply"

    releasenotes = "!~/bin/git-releasenotes-local"
    releasenotes-copilot = "!~/bin/git-releasenotes-copilot"
```

Note: We recommend to use local operations over using copilots credits, therefore, the default command uses the local LLM. You can change this preference on your behalf.

---

# GitHub Copilot CLI

The Copilot-based commands require the GitHub Copilot CLI.

Install it using the official instructions provided by GitHub.

After installation, ensure that the executable is available as:

```bash
copilot
```

You must also authenticate the CLI before using the scripts.

Example:

```bash
copilot auth login
```

Verify the installation:

```bash
copilot --help
```

Once authenticated, the following commands become available:

- `git suggest-copilot`
- `git plan-copilot`
- `git releasenotes-copilot`

---

# Local LLM Support (LM Studio)

Instead of GitHub Copilot you can use a locally running language model.

The scripts are designed to work with any **OpenAI-compatible API**.

The documentation uses **LM Studio** as an example.

## Install LM Studio

Using Homebrew:

```bash
brew install --cask lm-studio
```

Launch LM Studio, download a model of your choice and load it.

Examples:

- Gemma
- Qwen
- Llama
- Mistral

---

## Start the API Server

Enable the OpenAI-compatible API server inside LM Studio.

The default endpoint is:

```
http://127.0.0.1:1234
```

---

## Create an API Key

LM Studio allows protecting the local API using an API key.

Create a key inside the API Server settings.

Although the server runs locally, using an API key is recommended because it prevents accidental unauthenticated access.

---

## Configure Environment Variables

Add the following variables to your shell profile (`~/.zshrc`, `~/.bashrc`, etc.).

API key:

```bash
export LOCAL_LLM_APIKEY="your-api-key"
```

If your LM Studio server is not running on the default address, configure the host as well:

```bash
export LOCAL_LLM_HOST="http://127.0.0.1:8989"
```

If `LOCAL_LLM_HOST` is not defined, the scripts automatically use:

```
http://127.0.0.1:1234
```

Reload your shell:

```bash
source ~/.zshrc
```

or

```bash
source ~/.bashrc
```

The local commands are now available:

```bash
git suggest
git plan
git releasenotes
```

---

# Available Commands

## Create a commit message

Using the local LLM:

```bash
git suggest
```

Using GitHub Copilot:

```bash
git suggest-copilot
```

---

## Create a commit plan

Using the local LLM:

```bash
git plan
```

Using GitHub Copilot:

```bash
git plan-copilot
```

---

## Apply a planned commit

Show the current plan:

```bash
git plan-apply
```

Apply a single slice:

```bash
git plan-apply 1
```

Automatically apply all remaining slices:

```bash
git plan-apply all
```

---

## Create customer-ready release notes

Using the local LLM:

```bash
git releasenotes <start> <end>
```

You can use tags for the start and end parameters. For example:

```bash
git releasenotes RELEASE_08 RELEASE_09
```

With `-p`, the changes from the commits are also passed to the local model. This can improve the result, but it may also exceed the model's context window.

```bash
git releasenotes -p <start> <end>
```
The command sends this Git log range to the local model:

```bash
git --no-pager log --pretty=format:'%h%x09%s%x09%b' <start>..<end>
```

The generated release notes are printed as Markdown.


Using GitHub Copilot:

```bash
git releasenotes-copilot <start> <end>
```

With `-p`, the changes from the commits are also passed to Copilot:

```bash
git releasenotes-copilot -p <start> <end>
```

---

## Update a branch safely

Pull the current branch:

```bash
git pullnow
```

Update another branch while preserving local changes:

```bash
git pullnow develop
```

or

```bash
git pullnow main
```

---

## Cleanup local branches

Show an interactive cleanup plan:

```bash
git cleanup
```

The script will:

- fetch remote changes
- prune obsolete remote references
- synchronize tags
- list merged local branches that can be deleted
- ask for confirmation before making any changes

---

# Notes

These scripts intentionally favor **interactive workflows** over fully automatic execution.

Potentially destructive operations (such as deleting branches) always require confirmation, and generated commit messages can be reviewed before the commit is created.