# Changelog: EdisonLabs Adobe Analytics

## Releases

### 2.0.0, 2026-12-23
- [EDN-12915] Added Drupal 11 support (`core_version_requirement: ^10 | ^11`). Drupal 8 and 9 are no longer supported.
- [EDN-12915] Replaced `user_roles()`, removed in Drupal 11, with `Role::loadMultiple()`. The settings page and the data layer form returned HTTP 500 on Drupal 11.

### 1.9.0, 2025-01-28
- Upgraded Token to ~1.13.

### 1.8.0, 2024-04-11
- Upgraded Token to 1.13.
