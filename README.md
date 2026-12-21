<h1 align="center">Whetstone</h1>

<p align="center">
  A Laravel package with console commands like <code>php artisan make</code> for generating self-defined PHP blank classes: <code>Helper</code>, <code>Presenter</code>, <code>Repository</code>, <code>Service</code> and <code>ViewComposer</code>.
</p>

<p align="center">
  <a href="#installation">Installation</a> ·
  <a href="#usage">Usage</a> ·
  <a href="#commands">Commands</a> ·
  <a href="#testing">Testing</a> ·
  <a href="#security">Security</a>
</p>

<p align="center">
  <a href="https://github.com/saberLiou/Whetstone/actions/workflows/tests.yml"><img src="https://img.shields.io/github/actions/workflow/status/saberLiou/Whetstone/tests.yml?branch=master&label=CI&logo=github" alt="GitHub Actions CI" /></a>
  <a href="https://packagist.org/packages/saberliou/whetstone"><img src="https://img.shields.io/packagist/dt/saberliou/whetstone" alt="Total Downloads" /></a>
  <a href="https://packagist.org/packages/saberliou/whetstone"><img src="https://img.shields.io/packagist/v/saberliou/whetstone" alt="Latest Version on Packagist" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-main.svg" alt="License: MIT" /></a>
</p>

<p align="center">
  <a href="https://www.php.net"><img src="https://img.shields.io/badge/PHP-7.2_%7C_7.3_%7C_7.4-777BB4?logo=php" alt="PHP 7.2 | 7.3 | 7.4" /></a>
  <a href="https://laravel.com"><img src="https://img.shields.io/badge/Laravel-5.8-FF2D20?logo=laravel" alt="Laravel 5.8" /></a>
</p>

## Installation

Via Composer

```sh
$ composer require saberliou/whetstone --dev
```

## Usage

```sh
$ php artisan vendor:publish --provider="saberLiou\Whetstone\WhetstoneServiceProvider"
```

to decide the directory path of carved class by the namespace.

## Commands

```sh
$ php artisan carve:helper {name} [--force]
$ php artisan carve:presenter {name} [--force]
$ php artisan carve:repository {name} [--model=] [--force]
$ php artisan carve:service {name} [--force]
$ php artisan carve:view-composer {name} [--force]
```

- `name` is the class name, which may contain sub-namespaces separated by `/` or `\` (e.g. `Admin/UserService`).
  The class is carved under the configured root and namespace (e.g. `App\Services\Admin\UserService` in `app/Services/Admin/UserService.php`).
- `--force` overwrites the class if it already exists. Otherwise the command fails with exit code 1.
- `--model` is the model bound to the repository, which is asked for if not given (and required with `--no-interaction`).
  It is resolved under the application namespace (and its `Models` namespace if the `app/Models` directory exists),
  unless it already starts with the application namespace. A leading `\` gives a fully qualified model (e.g. `--model='\Domain\Models\User'`).

## Testing

```sh
$ composer install
$ composer test
```

## Security

If you discover any security related issues, please email saberliou@gmail.com instead of using the issue tracker.

## License

[MIT](LICENSE) © saberLiou
