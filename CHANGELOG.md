# Changelog

## 2.3.3 (2026-12-04)

- Declare compatibility with WordPress 7.2.

## 2.3.2 (2026-10-16)

- Use the site timezone when selecting activity for retention cleanup
- Trash the oldest eligible activity first

## 2.3.1 (2026-10-15)

- Record WP-CLI core updates as user updates instead of automatic updates

## 2.3.0 (2026-10-06)

- Store descriptive titles for new activity records
- Log post transitions to draft, pending, and published statuses
- Preserve registered activity types while activity is inserted
- Make IP address and user-agent evidence read-only while retaining administrator repair fields
- Populate editable action values from registered activity actions
- Restore individual activity editing on modern WordPress versions

## 2.2.3 (2026-09-16)

- Require WordPress 6.4 or newer

## 2.2.2 (2026-09-15)

- Scope registered activity metadata to the activity post type
- Avoid undefined array-key warnings when activity metadata is incomplete
- Correct child-theme update logging
- Avoid double-encoding plugin action links
- Add a filter for the activity post type ID
- Add scheduled cleanup for activity older than fourteen days
- Improve PHP 8.2 compatibility

## 2.2.1 (2021-05-29)

- Update author information
- Add the sponsor link

## 2.2.0

- Correct filtering by user
- Improve WP User Profiles compatibility
- Restore individual activity items to their previous status
- Correct an Advanced Custom Fields compatibility problem

## 2.1.0

- Link users correctly in logout activity

## 2.0.2

- Escape administration row output
- Return IDs from extension points

## 1.1.0

- Prevent recursive logging while activity posts are inserted

## 1.0.0

- Publish the first stable release
- Log pending comments
- Improve must-use plugin compatibility

## 0.2.0

- Support WP User Profiles 0.2.0

## 0.1.10

- Add missing plugin-deletion activity

## 0.1.9

- Support WP User Profiles 0.1.9

## 0.1.8

- Correct a conflict that prevented widgets from saving

## 0.1.7

- Correct a list-table fatal error

## 0.1.6

- Prevent profile activity from appearing outside its intended context

## 0.1.5

- Update activity column names
- Add WP User Profiles support

## 0.1.4

- Improve compatibility with other plugins

## 0.1.3

- Add menu-position filtering
- Improve capability checks

## 0.1.2

- Improve administration styling
- Add metadata sanitizers

## 0.1.1

- Improve administration styling

## 0.1.0

- Publish the initial release
