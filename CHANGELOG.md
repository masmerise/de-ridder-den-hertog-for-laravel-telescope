# Changelog

All notable changes to `de-ridder-den-hertog-for-laravel-telescope` will be documented in this file.

## 2.0.0 - 2026-11-29

- Require PHP 8.6
- CI runs on PHP 8.6
- Dev tooling: de-ridder-den-hertog-php-sdk ^2.0, Larastan ^3.15, Pint ^1.32.3, Testbench ^11.3, PHPUnit ^13.4.8

## 1.2.0 - 2026-11-22

- Record requests sent through Saloon's GuzzleSender (SDK 1.2+) via Saloon global middleware instead of Laravel's Http facade events
- Recognise the test environment endpoint (`test.renh.online`) when unwrapping and tagging

## 1.1.0 - 2026-11-22

- Laravel 13 support

## 1.0.0 - 2025-12-14

- Initial release