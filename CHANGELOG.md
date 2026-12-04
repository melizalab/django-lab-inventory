# Changelog

All notable changes to this project are documented in this file. The format is
based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Dates are
from the upload to PyPI. Numbers like #42 refer to issues on GitHub.

## [0.7.0] - unreleased

### Added

- Support for Django 6.0 and 6.1.

### Changed

- Requires Python 3.11 or later, Django 5.2 or later, and django-filter 25.1
  or later. Dependencies now have upper version bounds.

### Removed

- Support for Python 3.10 and Django 4.2.

### Deployment notes

- No new migrations.

## [0.6.1] - 2026-09-24

### Fixed

- Forms offered the accounts that were active, and the orders that were not
  yet placed, on the day the server started (#42).
- `Order.objects.completed()` and `not_completed()` ignored their `on_date`
  argument when deciding whether an order was placed.

## [0.6.0] - 2025-08-11

### Added

- Orders can be charged to more than one account (#13).
- Form to mark an order item as received.
- View to copy an existing item (#3).
- Link to add a new item from an item's page.
- Queryset methods for the total cost of orders and order items.

### Changed

- Renamed fields: `Order.created` to `created_at`, `Order.order_date` to
  `placed_on`, `Order.ordered_by` to `requested_by` (shown as "Requested by"),
  `Item.date_added` to `created_at`, `OrderItem.date_arrived` to `arrived_on`,
  and `Account.expires` to `expires_on`.
- `Order.account` is replaced by `Order.accounts`.
- `Order.ordered` is removed: an order is placed when `placed_on` is set.
- Requires Python 3.10 or later.

### Deployment notes

- Migrations 0009 to 0016 rename the fields above and copy each order's account
  to `accounts`. Update any code or templates that use the old names.

## 0.5.4 - 2023-08-29

### Added

- The account can be chosen when marking an order as placed, and is required
  (#12).
- The order list shows how many items have been received (#11).

### Fixed

- Ordering of the order list.

## 0.5.3 - 2023-08-25

### Fixed

- Badly formed vendor or manufacturer lookup URLs caused a server error.

## 0.5.2 - 2023-07-28

### Added

- Form to mark an order as placed.
- Confirmation page for deleting an order item.

### Changed

- Views that change the database require logging in.

## 0.5.1 - 2023-07-23

### Fixed

- Migrations were missing from the package.

## 0.5.0 - 2023-07-23

### Added

- Item list, and searching orders and items (#7).
- Forms to enter items (#8), create orders, and add items to an open order.
- Names of categories, manufacturers, units, and vendors, and vendor catalog
  numbers, must be unique (#9). A migration merges existing duplicates.

### Changed

- PTAO is renamed Account.
- Only active accounts are offered when creating an order (#10).

## 0.4.4 - 2023-01-24

### Fixed

- Packaging fixes (also 0.4.3).

## 0.4.2 - 2023-01-24

### Changed

- Support for Django 4.0.
- License changed to BSD 3-Clause.

## 0.4.1 - 2021-12-10

### Changed

- Support for Django 3.2.

## [0.4.0] - 2019-01-19

### Changed

- Support for Django 2.x.

## [0.3.4] - 2018-03-09

### Added

- Email addresses for manufacturers and vendors.

## [0.3.3] - 2017-06-23

### Fixed

- Missing migration (0.3.2 was not uploaded to PyPI).

## [0.3.1] - 2017-06-22

### Fixed

- Deprecation errors with Django 1.11.

## 0.3.0 - 2016-11-03

### Changed

- Support for Django 1.10, and help text for some fields.

## 0.2.0 - 2016-01-13

### Changed

- Orders are made up of order items, each with a quantity and cost. Data from
  0.1 must be migrated by hand.
- Items link to vendor and manufacturer sites.
- Accounts (PTAOs) have an expiry date.
- Requires Python 3 and Django 1.8.

[0.7.0]: https://github.com/melizalab/django-lab-inventory/compare/v0.6.1...HEAD
[0.6.1]: https://github.com/melizalab/django-lab-inventory/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/melizalab/django-lab-inventory/compare/v0.5.4...v0.6.0
[0.4.0]: https://github.com/melizalab/django-lab-inventory/compare/v0.3.4...v0.4.0
[0.3.4]: https://github.com/melizalab/django-lab-inventory/compare/0.3.3...v0.3.4
[0.3.3]: https://github.com/melizalab/django-lab-inventory/compare/0.3.2...0.3.3
[0.3.1]: https://github.com/melizalab/django-lab-inventory/compare/0.3.0...0.3.1
