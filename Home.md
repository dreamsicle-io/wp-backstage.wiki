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

Runs the `clean-pot` and `clean-docs` scripts.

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

Runs the `remove-hooks` and `add-hooks` scripts.

```shell
composer run update-hooks
```

### Add git hooks

```shell
composer run add-hooks
```

### Remove git hooks

```shell
composer run remove-hooks
```

### Lint all code

Runs the `lint-php` script.

```shell
composer run lint
```

### Lint php files

```shell
composer run lint-php
```

### Fix and format all code

Runs the `fix-php` script.

```shell
composer run fix
```

### Fix and format php files

```shell
composer run fix-php
```