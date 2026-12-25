**English** · [Français](README.fr.md)

# Official SSHRUST plugins

The list of official [SSHRUST](https://github.com/hermash-git/SSHrust) plugins: `official.toml`,
signed by the SSHRUST "plugins" key (`53C54BDDA676E364`, distinct from the app's update key) and
published as the latest release of this repository.

A plugin is **official** only if its repository is in this list **and** its release is signed by
the same "plugins" key. SSHRUST then shows a green "Official plugin" pill and reserves its id.
Every other plugin is shown as unofficial.

## Changing the list

1. Edit `official.toml`: add a `[[plugin]]` (`id`, `repo`) or withdraw a version with a
   `[[revoked]]` (`id`, `version`).
2. **Raise `serial`**: SSHRUST refuses a list older than the one it already kept, so an old list
   can never bring a withdrawn version back.
3. Push to `main`: the workflow signs the files and publishes the release `list-<serial>`.

`catalog.toml` gives the name and description (French and English) shown for each official plugin
in the Plugins page, where it installs in one click (SSHRUST 0.4.1 and later). It is signed with
the same key and published in the same release; changing it also needs a higher `serial`.

The workflow needs the secret `MINISIGN_SECRET_KEY` (the "plugins" secret key, never committed).
How plugins are written and published: [docs/plugins.md](https://github.com/hermash-git/SSHrust/blob/main/docs/plugins.md).
