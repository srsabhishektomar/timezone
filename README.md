# Timezone

Timezone is a custom Drupal module that displays the current local date and
time for a configured city. It provides a configuration form, a date/time
service, and a block rendered with a Twig template.

## Requirements

- Drupal 9.1 or Drupal 10

## Installation

1. Place this module in your Drupal site's `modules/custom/timezone` directory.
2. Enable **Timezone** from the Extend page (`/admin/modules`) or with Drush:

   ```sh
   drush en timezone
   ```

On installation, the module supplies its default settings. It also installs an
optional block placement for the Olivero theme.

## Configuration

Open **Configuration → Timezone configuration form**, or go to
`/admin/config/timezone/timezone-configuration-form`, and set the country, city,
and timezone. The form currently offers these timezones:

- America/Chicago
- America/New_York
- Asia/Tokyo
- Asia/Kolkata
- Europe/Amsterdam
- Europe/Oslo
- Europe/London

The route currently requires the **Edit any article content** permission.

## Block

The **Timezone Block** displays the configured time, date, and city and country.
The date is formatted as `l, d F Y` and the time as `h:i A`.

The module includes an optional placement in the Olivero theme's header region,
visible to authenticated users. For other themes or regions, place the
**Timezone Block** through **Structure → Block layout**.

## Service

The `current.timezone` service provides the `Drupal\timezone\Service\CurrentTimezone`
class. Its `getCurrentDateTime()` method returns the current date and time in
the configured timezone; `getDateTimeFormat($dateFormat)` formats it using a
PHP date format string.
