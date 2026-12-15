# CheeseSolutions Flatpak repository
Signed Flatpak builds of the [CheeseSolutions](https://github.com/CheeseSolutions) apps, served at
**https://cheesesolutions.github.io/flatpak/** (CheeseHub ADR 0021).

```sh
flatpak install --user https://cheesesolutions.github.io/flatpak/io.github.CheeseSolutions.CheeseGit.flatpakref
```
The `.flatpakref` adds the `cheesesolutions` remote (and Flathub, for the runtime). `flatpak update` keeps the app
current.

## How it works
`.github/workflows/publish.yml` runs every 6 hours. `cheese flatpak check` compares each app's newest stable release
with the live `state.json`. On a change, `cheese flatpak build` repackages each app's release tarball with its
`packaging/flatpak/<app-id>.yml.in`, on x86_64 and aarch64 runners. `cheese flatpak publish` merges both, signs
everything with the suite key (the same as [packages](https://github.com/CheeseSolutions/packages)) and the site is
deployed. Finally every app is installed from the live site in Fedora.

Nothing here is edited by hand. Only apps with a new release are built; the others keep their live build. If an app fails
to build, its published version stays up, the rest is published, and the run fails at the end (CheeseHub ADR 0027). A
manual run with `force` rebuilds every app, which a change to an app's template without a release needs.
The manifests are not meant for Flathub.

Secrets: the org secrets `PACKAGES_GPG_KEY` and `PACKAGES_GPG_PASSPHRASE` (limited to `packages` and `flatpak`).

A publish run that fails is retried after 10 and 45 minutes. If it still fails, `publish-watch.yml` opens an issue here, and
the next successful run closes it (CheeseHub ADR 0028).
