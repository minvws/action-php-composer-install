# PHP Composer Install GitHub Action

This repository provides a reusable GitHub Action for installing the dependencies of a PHP project that uses Composer.
It sets up PHP (with Composer, optional extensions and a coverage driver) using `shivammathur/setup-php` and runs
`composer install`.

## Installation

### Requirements

- The repository must be checked out in an earlier step (for example with `actions/checkout`).
- A `composer.json` (and preferably `composer.lock`) in the repository.
- For private Composer dependencies hosted on GitHub: a GitHub token (for example `secrets.REPO_READ_ONLY_TOKEN`),
  passed as `composer-auth-token`.

### Install

No installation is needed. Reference the action in a workflow step:

```yaml
uses: minvws/action-php-composer-install@v1
```

## Configuration

The action has the following inputs:

| Name                         | Required | Default  | Description                                                                                       |
| ---------------------------- | -------- | -------- | ------------------------------------------------------------------------------------------------- |
| `php-version`                | yes      | `'8.3'`  | Which PHP version to use. For example `'8.4'`, `'8.3'` or `'8.2'`.                                |
| `extensions`                 | no       |          | PHP extensions to install (like `zip, pcov, xdebug, pgsql`).                                      |
| `coverage`                   | no       | `'none'` | Setup code coverage driver.                                                                       |
| `composer-auth-token`        | no       |          | A GitHub authentication token. Supports both Classic and Fine-grained tokens.                     |
| `composer-install`           | yes      | `'yes'`  | Whether to run Composer install. Values: `'yes'` or `'no'`.                                       |
| `composer-with-dev-packages` | no       | `'yes'`  | Whether to install dev packages. Values: `'yes'` or `'no'`.                                       |
| `composer-args`              | no       |          | Additional arguments to pass to Composer (like `'--optimize-autoloader --ignore-platform-reqs'`). |

Composer always runs with `--no-ansi --no-interaction --no-scripts --no-progress --prefer-dist`; `--no-dev` is added
when `composer-with-dev-packages` is `'no'`.

### Outputs

The action provides the following outputs:

| Name          | Description                         |
| ------------- | ----------------------------------- |
| `php-version` | The PHP version that was installed. |

## Usage

To use the action, add it to a workflow in your repository:

```yaml
name: Build PHP project

on:
  workflow_dispatch:
  pull_request:
  push:
    branches:
      - main

jobs:
  build-php:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v5

      - name: Install dependencies
        uses: minvws/action-php-composer-install@v1
        with:
          php-version: <php_version>
          composer-auth-token: ${{ secrets.REPO_READ_ONLY_TOKEN }}
```

Replace `<php_version>` with the PHP version you want to use. For example `'8.3'`.

In this basic example, the workflow is executed automatically on push to the `main` branch and on any pull request. And
thanks to the `workflow_dispatch` trigger it can also be executed manually from the repository's Actions tab.

## Contributing

If you encounter any issues or have suggestions for improvements, please open an issue or submit a pull request on the
[GitHub repository](https://github.com/minvws/action-php-composer-install).
For non-trivial changes, we recommend opening an issue first so we can discuss your planned changes.
This increases the chance that your pull request will be accepted.

If you want to contribute a new pipeline, please check the reusable workflow guidelines in the
[GitHub documentation](https://docs.github.com/en/actions/using-workflows/reusing-workflows#creating-a-reusable-workflow).

## License

This repository is released under the EUPL-1.2 license. See [LICENSE](./LICENSE) for details.

This repository follows the [REUSE Specification](https://reuse.software/spec-3.3/).
See [REUSE.toml](./REUSE.toml) for details.

## Part of iCore

This package is part of the iCore project.
