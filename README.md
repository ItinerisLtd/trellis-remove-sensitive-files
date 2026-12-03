# trellis-remove-sensitive-files

[![GitHub tag](https://img.shields.io/github/tag/ItinerisLtd/trellis-remove-sensitive-files.svg)](https://github.com/ItinerisLtd/trellis-remove-sensitive-files/tags)
[![license](https://img.shields.io/github/license/ItinerisLtd/trellis-remove-sensitive-files.svg)](https://github.com/ItinerisLtd/trellis-remove-sensitive-files/blob/main/LICENSE)

Remove publicly readable build and dependency files from the themes of a Trellis release during deploy.

## The problem

Sensitive files are sometimes deployed to a server.

`vendor/composer/installed.json` lists every installed package and its exact version.

`package.json`, `yarn.lock` and `phpcs.xml` do the same for the build tooling.

`auth.json` can hold Composer credentials.

A web server can serve files like these unless it blocks them.

We might not have control of the web server, or might not want to rely on the web host to block them.

## What this role does

In the `deploy_finalize_after` hook it removes the following from every directory in `web/app/themes`.

From each theme root:

- `vendor/composer/installed.json`
- `composer.lock`, `auth.json`, `package.json`, `package-lock.json`, `yarn.lock`
- `phpcs.xml*`, `.phpcs.xml*`, `.npmrc`
- `CHANGELOG.md`, `README.md`, `LICENSE.md`, `CODE_OF_CONDUCT.md`
- `jsconfig.json`, `bud.config.*`, `tailwind.config.*`
- `.eslintrc*`, `.prettierrc*`, `.stylelintrc*`, `.editorconfig`, `.gitattributes`, `.nvmrc`, `.bladeformatterrc`
- `.travis.yml`, `.github`, `.budfiles`, `.cache-loader`

From anywhere under each theme's `vendor` directory:

- Markdown files and licence text files (`LICENSE`, `LICENSE.txt`, `LICENSE-MIT`).
  Files named like a licence with any other extension, such as `license.php` or `license.twig`, are kept.

It never removes the theme `composer.json`, `theme.json`, `vendor/composer/installed.php`, or any `composer.json` inside `vendor`.

It runs after the `current` symlink switches, so the files are removed within seconds of the new release going live.

## Acorn

Acorn reads each `vendor/composer/installed.json` to find the service providers of the installed packages.
It caches the result, called the package manifest, in `web/app/cache/acorn/framework/cache/packages.php`.
If `installed.json` is missing when the manifest is built, Acorn silently loses the service providers of every theme package, and nothing reports an error.

When Acorn is installed (in the Bedrock root or in a theme), the role does this before it removes `installed.json`:

1. Runs `wp acorn package:discover` while `installed.json` still exists, so Acorn caches the manifest.
2. Removes `installed.json` only when the cached manifest exists.
   If it does not, `installed.json` is kept (for example when Acorn is not active on the default site, or caches the manifest elsewhere).

The role checks for the cached manifest, not the exit code of `wp acorn package:discover`.

It looks for the manifest in `web/app/cache/acorn/framework/cache/` and in each theme's `storage/framework/cache/`.
The second is where Acorn writes it when a theme has a `storage` directory.

Both steps need WordPress to be installed.
When WordPress is not installed yet, the role skips them and keeps `installed.json`, and the next deploy removes it.
The installed check is the one Trellis already runs in `roles/deploy/hooks/finalize-before.yml`, which sets `wp_installed`, so the role makes no WP-CLI call for it.
Database and configuration errors, and multisite networks that are not set up yet, are handled there.

Whenever `installed.json` is kept, the deploy log prints a `WARNING` line saying the file stays publicly readable until the next deploy.
A failing `wp acorn package:discover` does not fail the deploy.

The role only builds the manifest while an `installed.json` is still present, so a re-run never overwrites a cached manifest with an empty one.

Two things outside this role can still break the cached manifest after a deploy.
`wp acorn optimize:clear` deletes `packages.php`, and the next boot rebuilds it without `installed.json`.
Running `wp acorn package:discover` by hand has the same effect.
Redeploy to restore it.

The role only touches themes.
Acorn also builds the manifest from the `installed.json` of the Bedrock root and of active plugins that ship a `vendor` directory, and the role leaves those alone.

## Requirements

- Trellis [c2f6eeb](https://github.com/roots/trellis/commit/c2f6eebda47b7351c086fa662929c13d346807f3) (v1.15.0) or later, for:
  - the `deploy_finalize_after` hook (`roles/deploy/tasks/finalize.yml`)
  - the `wp_installed` fact, set for single sites and multisite by Trellis's own `roles/deploy/hooks/finalize-before.yml`, which must stay in `deploy_finalize_before`

  The role stops with a clear message if `wp_installed` is not set.
- Bedrock
- WP-CLI on the server
- Acorn 6, for sites that use Acorn, installed in the Bedrock root or in a theme

[Radicle](https://roots.io/radicle/) sites do not need this role.
Their `vendor/`, `package.json` and the other files it removes are outside the web root.

## Installation

Add this role to `galaxy.yml`:

```yaml
# galaxy.yml
- src: itinerisltd.trellis_remove_sensitive_files
  version: x.x.x # Check for latest version!
```

Install it:

```bash
trellis galaxy install
```

## Usage

Add the role to the `deploy_finalize_after` hook, after the project's own entries.
Setting `deploy_finalize_after` replaces the Trellis default list, so keep the default entry:

```yaml
# group_vars/all/deploy-hooks.yml
# Learn more on https://roots.io/trellis/docs/deployments/#hooks
deploy_finalize_after:
  - "{{ playbook_dir }}/roles/deploy/hooks/finalize-after.yml"
  - "{{ playbook_dir }}/vendor/roles/itinerisltd.trellis_remove_sensitive_files/tasks/main.yml"
```

## Variables

Hooks include the tasks file directly, so these are optional overrides set in `group_vars`, not role defaults.

| Variable | Default | Description |
| --- | --- | --- |
| `trellis_remove_sensitive_files_theme_files` | The list above | Names or patterns removed from each theme root. Replaces the default list. |
| `trellis_remove_sensitive_files_theme_vendor_patterns` | Markdown files and licence text files | Python regular expressions, matched against file names anywhere under each theme's `vendor`. Replaces the default patterns. |
