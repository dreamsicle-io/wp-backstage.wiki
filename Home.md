Create standardized and deployable WordPress objects like post types with meta boxes and custom fields, taxonomy terms with custom fields, options pages with custom fields and widgets with custom fields; and extend existing WordPress objects like pages, posts, attachments, categories, tags, users and nav menu items.

## Getting Started

## Plugin Dependencies

## Development

### Install dependencies

After installing or updating, Composer will run the `update-hooks` script which will install Git hooks like `pre-commit`.

```shell
composer install
```

### Run a build

This will run both the `build-pot` and `build-docs` scripts.

```shell
composer run build
```

### Build the translation file

This will use the [WP CLI's i18n command](https://make.wordpress.org/cli/handbook) to build the `languages/wp-backstage.pot` file.

```shell
composer run build-pot
```

### Build the API reference

This will use [phpDocumentor](https://www.phpdoc.org) to generate an API reference for the plugin automatically using the code and doc blocks. The output will be placed in `/docs/reference`.

```shell
composer run build-docs
```

### Clean build

Runs the `clean-pot` and `clean-docs` scripts, removing all built files.

```shell
composer run clean
```

### Clean the translation file

Removes the `languages/wp-backstage.pot` file.

```shell
composer run clean-pot
```

### Clean the API reference

Recursively remove all files from and including the `docs/reference` directory.

```shell
composer run clean-docs
```

### Update git hooks

Install the Git hooks like `pre-commit` found in the root of the project to the `.git/hooks` directory. After making updates to the `pre-commit` hook file found in the root, run this command to install it. This allows for simpler management of the Git hook scripts. Runs the `remove-hooks` and `add-hooks` scripts.

```shell
composer run update-hooks
```

### Add git hooks

Add the Git hooks like `pre-commit` found in the root of the project to the `.git/hooks` directory. Typically, `composer run update` hooks should be used instead to install the Git hooks, as it will run the `remove-hooks` script to remove existing hooks before installing the new ones.

```shell
composer run add-hooks
```

### Remove git hooks

Remove all Git hooks from the `.git/hooks` directory.

```shell
composer run remove-hooks
```

### Lint all code

Runs the `lint-php` script.

```shell
composer run lint
```

### Lint php files

Uses [PHP Code Sniffer (phpcs)](https://github.com/squizlabs/PHP_CodeSniffer) managed by the configuration found in the `phpcs.xml` file to lint php files using the [WordPress coding standards](https://github.com/WordPress/WordPress-Coding-Standards).

```shell
composer run lint-php
```

### Fix and format all code

Runs the `fix-php` script.

```shell
composer run fix
```

### Fix and format php files

Uses [PHP Code Sniffer's Code Beautifier and Fixer (phpcbf)](https://github.com/squizlabs/PHP_CodeSniffer) managed by the configuration found in the `phpcs.xml` file to fix and format php files using the [WordPress coding standards](https://github.com/WordPress/WordPress-Coding-Standards).

```shell
composer run fix-php
```