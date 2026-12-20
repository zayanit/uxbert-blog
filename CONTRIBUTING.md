# Repository Guidelines

## Run the blog locally

Use PHP 8.2 or later with PDO SQLite, Composer 2, Node.js, and npm. From
the root of a fresh clone, install the locked dependencies and generate a
local application key.

```sh
cp .env.example .env
composer install
php artisan key:generate
npm ci
touch database/database.sqlite
```

For local SQLite development, set `DB_CONNECTION=sqlite` in `.env` and
replace `DB_DATABASE` with the absolute path to `database/database.sqlite`.
Run `php artisan migrate` to create the tables.

Start Laravel with `php artisan serve` and Vite with `npm run dev` in a
second terminal. Open `/posts` at the address Laravel prints.

## Find the code

- Follow post routes from `routes/web.php` to `app/Http/Controllers/PostsController.php`.
  Keep validation in `app/Http/Requests/PostsRequest.php` and ownership
  checks in `app/Policies/PostPolicy.php`.
- Put models in `app/Models/` and schema changes in `database/migrations/`.
- Edit Blade templates in `resources/views/`. Vite builds
  `resources/js/app.js` and `resources/sass/app.scss` into `public/build/`.

## Follow the project style

Use the Laravel preset in `.styleci.yml` and follow `.editorconfig`.
Indent PHP with four spaces and YAML with two. Use StudlyCase for classes,
camelCase for methods and variables, and snake_case for database columns.

## Test changes

Put model and policy tests in `tests/Unit/` and HTTP behavior in
`tests/Feature/`. Use PHPUnit’s `#[Test]` attribute and descriptive names
such as `a_user_can_update_a_post`. For permission changes, test both
the owner’s successful update and another user’s 403 response.

- Run `vendor/bin/phpunit --filter ManagePostsTest` for post workflows.
- Run `vendor/bin/phpunit` before submitting. The suite uses in-memory SQLite.
- Run `npm run build` to verify production assets after frontend changes.
- For PHP dependency changes, run `composer validate --strict`,
  `composer check-platform-reqs`, and `composer audit`. Run `npm audit` for npm changes.

## Submit a pull request

Keep commits focused. Use prefixes such as `fix:`, `test:`, or `fix(deps):`.
Target `master`, explain the behavior change, link related issues, and list
the checks you ran and their results. Flag migrations or configuration changes.
Include screenshots for visible UI changes.

Keep `.env`, credentials, and generated assets out of commits. Review
[SECURITY.md](SECURITY.md) before changing authentication or deployment.
