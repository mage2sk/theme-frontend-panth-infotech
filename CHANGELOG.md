# Changelog

All notable changes to this extension are documented here. The format
is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [1.0.22] - 2026-11-29

### Added
- PHP 8.5 support. Magento 2.4.9 runs on PHP 8.5; the theme's PHP files were linted on PHP 8.5.

## [1.0.21] - 2026-10-30

### Changed
- Released under the MIT License: this module is free and open-source software.

## [1.0.20] - 2026-10-07

### Fixed
- Product page buy row (`Magento_Catalog/templates/product/view/product-info.phtml`): the WhatsApp inquiry button was a white bordered square next to the round tinted wish list and compare buttons. It now uses the same round tinted style (44px on phones, 40px from 768px up) and stays on the same line as those buttons on tablets.
