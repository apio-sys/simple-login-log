=== Simple Login Log ===
Contributors: maxchirkov,apiosys
Tags: login, log, users
Requires at least: 6.5
Tested up to: 7.2
Stable tag: 2.1.0
Requires PHP: 7.4
License: MIT
License URI: https://github.com/apio-sys/simple-login-log/blob/main/LICENSE

This plugin keeps a log of WordPress user logins. Offers user and date filtering, and export features.

== Description ==

Simple log of user logins. Tracks user name, time of login, IP address and browser user agent.

**Features include:**

1. ability to filter by user name, successful/failed logins, month and year;
2. export into CSV file;
3. log auto-truncation;
4. option to record failed login attempts.

**Translations:**

- German [de_DE] by Philipp Moore
- Russian [ru_RU]
- Ukrainian [ua_UA]
- French [fr_FR] by Mehdi Hamida

* Author: Max Chirkov
* Author: Joris Le Blansch

== Installation ==

1. Install and activate like any other basic plugin.
2. If you wish to set log truncation or opt-in to record failed login attempts, go to Settings => General. Scroll down to Simple Login Log.
3. To view login log, go to Users => Login Log. You can export the log to CSV file form the same page.

Screen Options are available at the top of the Login Log page. Click on the *Screen Options* tab to expand the options section. You'll be able to change the number of results per page as well as hide/display table columns.

== Frequently Asked Questions ==

= My site is behind a reverse proxy or CDN and the log shows the IP address of the proxy =

Since version 2.1.0 the `X-Forwarded-For` header is ignored by default, because any visitor can fake it. List the addresses of your proxies (single IP addresses or CIDR ranges) in a small plugin or in the `functions.php` file of your theme:

`add_filter( 'simple_login_log_trusted_proxies', function() {
    return array( '10.0.0.5', '192.168.0.0/16' );
} );`

== Screenshots ==

1. Simple Login Log Settings.
2. Login Log Management Screen.

== Changelog ==
= Version 2.1.0 - 2026-12-30 =
* Security: fixed a PHP object injection vulnerability (CVE-2026-160012). Login details are now stored as JSON, and entries from older versions are read without creating objects. Reported by Fernando Bortotti (FreeBSD Brasil) via Patchstack.
* Security: the log table now uses the character set of WordPress. Existing tables are converted on the first visit to the admin area.
* Security: failed logins are no longer recorded when "Log Failed Attempts" is not selected.
* Security: the `X-Forwarded-For` header is no longer trusted by default. If your site is behind a reverse proxy, see the FAQ.
* Security: values that a spreadsheet could run as a formula are neutralized in the CSV export.
* Security: added permission checks to the export and delete actions, and a nonce check to the screen options.
* Fixed: logins with a very long username or IP header were not recorded.
* Fixed: the database update check ran on every request on multisite and on sites with an empty log.

= Version 2.0.2 - 2026-05-14 =
* Fixed: broken monthly filters.

= Version 2.0.1 - 2026-04-09 =
* Fixed: _load_textdomain_just_in_time error (since WP 6.7).
* Fixed: missing_direct_file_access_protection.
* Fixed: some minor deprecated code issues.
* Removed incomplete/unreliable translations.
* Reviewed and lowered PHP backwards compatibility to 7.4 still needed by some.
* Fixed: broken CSV export functionality.

= Version 2.0.0 - 2025-11-26 =
* Code completely re-factored for modern standards.
* Fixed : CVE-2025-49438.

**Version 1.1.3**

- Minor fix.

**Version 1.1.2**

- Fixed: logins were not recorded due to (multiple) agent roles assigned to the same user a longer than 30 characters.
- Fixed: sql injection vulnerability.

**Version 1.1.0**

- WP 4.6 compatibility update

**Version 1.1.0**

- Fixed: some SQL queries were requesting all records, which caused some sites to run out of memory.
- Numerous minor fixes and improvements.
- Added Chinese and French translations.
- New Feature: Delete All link - deletes all log records at once.

**Version 1.0**

- WP 3.8 compatibility update.

**Version 0.9.6**

- Bug Fix: records weren't truncated in multi-site setup.
- Added German, Russian and Ukrainian translations.

**Version 0.9.5**

- Fixed: filtered log results weren't getting exported correctly.
- Improvement: log real IP per [Alexander's recommendation](http://wordpress.org/support/topic/log-real-ip).
- Added Persian translation.

**Version 0.9.4 - Highly Advised!**

- Numerous vulnerability fixes!

**Version 0.9.3**

- Improvement: search by partial user name as well as partial IP address per [Commeuneimage's recommendation](http://wordpress.org/support/topic/plugin-simple-login-log-small-enhancement-suggested-on-search-feature).
- Updated POT file.
- Added uninstall.php to all plugin's data from the database on plugin deletion.

**Version 0.9.2**

- Daily cron job with log truncation didn't work.

**Version 0.9**

- Changed access to the log for users with capability to "list_users".

**Version 0.8**

- Bug Fix: Columns' checkboxes weren't showing in Screen Options in WP 3.3.

**Version 0.7**

- Added user role filter via link. Filter will apply only to newly registered logins, because user roles weren't recorded in versions prior to v.0.6.

**Version 0.6**

- Added new column - User Role.
- Minor PHP warning notices cleanup.

**Version 0.5**

- Bug fix: in_array() warning for hidden columns not returning an array.

**Version 0.4**

- Added option to export filtered log results.
- Added Views filters All/Successful/Failed logins.
- Added Screen Options: number of items per page, output visibility options for table columns.
- Added *sll-output-data* filter, which allows to alter data output in each column of the table.
- Added support for localization.

**Version 0.3**

- Added support for third-party login plugins.
- Added option to log Failed Login Attempts.

== Other Notes ==

= Translation =

If you would like to contribute, the POT file is available in the *languages* folder. Translation file name convention is *sll-{locale}.mo*, where {locale} is the locale of your language. Fore example, Russian file name would be *sll-ru_RU.po*.

== Upgrade Notice ==

= 2.1.0 =
Important security release, please update immediately. If your site is behind a reverse proxy, see the FAQ about IP addresses.
