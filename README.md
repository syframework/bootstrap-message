# sy/bootstrap-message

[sy/bootstrap](https://github.com/syframework/bootstrap) plugin for adding "Message" feature in your [sy/project](https://github.com/syframework/project) based application.

## Installation

From your `sy/project` application directory:

```bash
composer require sy/bootstrap-message
```

The project's `post-update-cmd` hook then runs `@sy install`
(`sy/project` 8.0.0, `sy/bootstrap` ≥ 2.2):

1. `flyway repair` then `migrate` — on the core schema and on the plugin schema
   (`flyway_message_history`), from the package's own `sql/` directory, so
   `sql/install.sql` is no longer copied into the project;
2. `assets/css/app.css` — rebuilt when a plugin `.scss` file is newer than it; Gulp reads
   `protected/vendor/sy/bootstrap-*/scss/*.scss` directly, so
   `scss/_bootstrap-message.scss` is no longer copied into `protected/scss` nor imported
   into `app.scss`.

### Language files

The installer does not copy `lang/`: this package expects its translations at
`LANG_DIR/bootstrap-message`, so copy them once — and again after an upgrade that changes
them:

```bash
cp -r vendor/sy/bootstrap-message/lang/bootstrap-message protected/lang/
```

`composer install-plugin` no longer exists (`sy/project 8.0.0`); on a project older than
that, run `composer sy install` after the `composer require`.
