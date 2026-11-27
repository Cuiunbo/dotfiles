# Work-only Git setup

Use this profile on a development machine that needs repositories from GitHub, GitLab, or both. It requires Git, OpenSSH and Python 3.8 or newer. The script runs on macOS and Linux without the full Dotbot installation.

## Set up a machine

Transfer only this directory to the target machine. For a committed revision, run `git archive HEAD work-git` in the dotfiles repository and extract that archive on the target. Then run:

```sh
cd work-git
umask 077
profile_dir="${XDG_CONFIG_HOME:-$HOME/.config}/work-git"
mkdir -p "$profile_dir"
cp -n config.example.json "$profile_dir/config.json"
"${EDITOR:-vi}" "$profile_dir/config.json"
./work-git setup
./work-git public-keys
```

In `config.json`, enter your work commit name and email, each provider's SSH hostname, and its optional SSH port. Use `https_prefixes` only for private organizations or groups whose HTTPS Git URLs should use SSH, including the final slash. For GitHub, for example, `["example-org/"]` leaves HTTPS URLs for other organizations alone.

Register each printed **public** key with its corresponding provider. For a cluster that only pulls code, use read-only deploy keys scoped to the repositories it needs, or an approved automation identity with equivalent access. The script keeps one key per provider on each machine. Choose a passphrase for interactive use. On an approved unattended setup, an empty passphrase allows the repository-scoped key to be used without a prompt.

### Reuse an approved deployment key

If an existing Ed25519 key was issued specifically for this workload and is approved for the target, import it before `setup` generates the provider's key. After transferring the tool and its configuration, run this from the trusted source machine:

```sh
ssh TARGET '~/work-git/work-git import-key gitlab && ~/work-git/work-git setup' \
  < "$WORK_DEPLOY_KEY"
```

The import reads an unencrypted OpenSSH Ed25519 key from SSH stdin, derives its public key, and refuses to replace existing key material. Set `WORK_DEPLOY_KEY` to the path of the approved deployment key. Keep account-wide personal GitHub or GitLab keys on the workstation. For a first-time batch setup, import every approved key before running `setup`, or run `setup` interactively for providers that need a new key.

Add the providers' **verified SSH host keys** to `$profile_dir/known_hosts`. Compare fingerprints with the provider's documentation or your administrator before trusting them. For a custom SSH port, OpenSSH expects a host entry in the form `[hostname]:port`. Unverified or changed host keys cause the connection to fail.

## Clone and work

```sh
work_git="$PWD/work-git"
"$work_git" git clone git@gitlab.example.invalid:example-team/code-index.git code
"$work_git" git -C code submodule update --init ml-miles
"$work_git" git -C code status
```

Use the same wrapper for commits and pushes that need the work identity. It passes the work identity and SSH settings to Git for each invocation. Standard `git@host:group/repo.git` and `ssh://git@host/group/repo.git` URLs for configured hosts use their corresponding work key. Repository-relative submodule URLs resolve through Git. Public HTTPS dependencies can continue using their existing URLs outside the selected prefixes.

The wrapper skips personal global Git config and does not use the personal SSH agent or `~/.ssh/config`. Work keys, the working config, and the host trust file live in the private profile directory. They are generated or provisioned separately on every machine. Project API keys remain in the project's private runtime configuration. Run `setup` again after changing providers to regenerate the SSH configuration while keeping existing keys.
