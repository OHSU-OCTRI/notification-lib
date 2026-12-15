# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.0.1] - 2026-12-15

### Dependencies

- Run `npm audit fix` to resolve vulnerabilities (CIS-3965)
- Upgrade messaging-lib dependency from 1.0.0 to 1.0.1 (CIS-3968)

## [3.0.0] - 2026-11-12

### Dependencies

- Run `npm audit fix` to resolve vulnerabilities (CIS-3955)
- Upgraded to Java 21 and Spring Boot 4 (CIS-3901)

## [2.2.7] - 2026-10-14

### Fixed

- Fix release workflow by bumping central-publishing-maven-plugin from 0.11.0 to 0.12.0 (CIS-3915)

## [2.2.6] - 2026-10-13

**Do not use this version**

> 2.2.6 Release not published due to automation error

### Changed

- Add Spring Boot 4 branch to branches that publish artifacts (CIS-3901)

### Dependencies

- Bumps frontend-maven-plugin from 1.15.4 to 2.0.2 (CIS-3862)
- Bumps central-publishing-maven-plugin from 0.10.0 to 0.11.0 (CIS-3862)
- Run `npm audit fix` to resolve Node.js vulnerabilities (CIS-3889)

## [2.2.5] - 2026-09-16

### Dependencies

- Bumps common_lib from 2.1.1 to 2.1.3 (CIS-3862)
- Run `npm audit fix` to resolve Node.js vulnerabilities (CIS-3862)

### Dependencies

## [2.2.4] - 2026-08-21

### Added

- New actions workflow to update Node.js dependencies on a schedule (CIS-3820)

### Dependencies

- Run `npm audit fix` to resolve Node.js vulnerabilities (CIS-3824)

## [2.2.3] - 2026-07-29

### Changed

- Use shared GitHub Actions workflows (CIS-3773)
- Create a test build workflow to handle PRs (CIS-3773)

### Dependencies

- Bumps org.sonatype.central:central-publishing-maven-plugin from 0.10.0 to 0.11.0
- Bumps org.springframework.boot:spring-boot-starter-parent from 3.5.14 to 3.5.16
- Bumps org.octri.messaging:messaging_lib from 0.2.1 to 0.2.2
- Bumps org.octri.common:common_lib from 2.1.0 to 2.1.1
- Bumps org.octri.messaging:messaging_lib from 0.2.2 to 0.2.3
- Run `npm audit fix` to resolve Node.js vulnerabilities (CIS-3790)

## [2.2.2] - 2026-06-11

### Dependencies

- Use Node.js 24.x for front end tooling (CIS-3719)
- Run `npm audit fix` to resolve Node.js vulnerabilities (CIS-3719)
- Run `npm audit fix` to resolve Node.js vulnerabilities (CIS-3784)

## [2.2.1] - 2026-06-01

### Changed

- Upgrade to common-lib 2.1.0 and match Spring parent version (CIS-3709)

## [2.2.0] - 2026-04-17

### Added

- Add automatic registration of notification types defined by a `NotificationTypeProvider` interface (CIS-3607)

### Changed

- Bumped the common-lib dependency to 2.0.1-SNAPSHOT, to reflect changes in `table-filtering.js` (OPEN-363)
- Pinned common-lib to version 2.0.1 (CIS-3681)

## [2.1.0] - 2026-03-04

### Added

- Added a Noop NotificationValidator lambda (CIS-3588)

### Changed

- Declared NotificationValidator a functional interface for compile-time checking (CIS-3589)

## [2.0.0] - 2025-10-22

### Changed

- Potentially Breaking: Redesigned NotificationViewer interface to encourage thread safety. This only impacts applications that used the prepare method in 1.0.0. This has been replaced by prepareCache.
- Updated documentation for NotificationViewer

## [1.0.0] - 2025-10-21

### Added

- Added the method 'prepare' to NotificationViewer to allow applications to optimize performance. Default does nothing.

### Changed

- Breaking: The default NotificationStatus 'INACTIVE' has been replaced by 'INVALID' and 'FAILED'.

### Upgrading

- Applications can no longer refer to the enum value DefaultNotificationStatus.INACTIVE.
- Applications that have 'INACTIVE' notifications will see these appear in the 'All' tab, but they will no longer have their own filter. Developers may want to update older Notifications to match the new convention. In the notificationStatusMetadata field, those with a failed validation should be 'INVALID' and those with a failed dispatch should be 'FAILED'.

## [0.3.0] - 2025-10-16

### Added

- Added a method to NotificationDispatcher to support multiple dispatches (COMPASS-160)

### Changed

- Publish -SNAPSHOT releases to Maven Central. (CIS-3368)
- Provide recipient info in Notification status details on list page (COMPASS-160)
- Avoid escaping HTML when generating message content

## [0.2.0] - 2025-09-30

### Added

- Added a createAll method to the NotificationService

### Fixed

- Add missed translation to fixtures
- Remove reference to non-existent Mustache component

### Upgrading

- Add the translation message key `notificationList.filter.all` from [fixture\_\_notification_translations.sql](./setup/migrations/fixture__notification_translations.sql)

## [0.1.1] - 2025-09-19

### Fixed

- Support default date formatting in Notification form
- Add defaults to NotificationProperties as documented in the README
- Update the README to clarify the desired Spring Batch property settings

## [0.1.0] - 2025-09-12

### Added

- Initial implementation of the library (CIS-3203)
- Add a dedicated Task Scheduler for the batch jobs (CIS-3347)
- README documentation (CIS-3349)
- Add Vue infrastructure and delivery-details.js (CIS-3348)

### Changed

- Use Spring Boot Autoconfiguration (CIS-3347)

[unreleased]: https://github.com/OHSU-OCTRI/notification-lib/compare/v3.0.1...HEAD
[3.0.1]: https://github.com/OHSU-OCTRI/notification-lib/compare/v3.0.0...v3.0.1
[3.0.0]: https://github.com/OHSU-OCTRI/notification-lib/compare/v2.2.7...v3.0.0
[2.2.7]: https://github.com/OHSU-OCTRI/notification-lib/compare/v2.2.6...v2.2.7
[2.2.6]: https://github.com/OHSU-OCTRI/notification-lib/compare/v2.2.5...v2.2.6
[2.2.5]: https://github.com/OHSU-OCTRI/notification-lib/compare/v2.2.4...v2.2.5
[2.2.4]: https://github.com/OHSU-OCTRI/notification-lib/compare/v2.2.3...v2.2.4
[2.2.3]: https://github.com/OHSU-OCTRI/notification-lib/compare/v2.2.2...v2.2.3
[2.2.2]: https://github.com/OHSU-OCTRI/notification-lib/compare/v2.2.1...v2.2.2
[2.2.1]: https://github.com/OHSU-OCTRI/notification-lib/compare/v2.2.0...v2.2.1
[2.2.0]: https://github.com/OHSU-OCTRI/notification-lib/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/OHSU-OCTRI/notification-lib/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/OHSU-OCTRI/notification-lib/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/OHSU-OCTRI/notification-lib/compare/v0.3.0...v1.0.0
[0.3.0]: https://github.com/OHSU-OCTRI/notification-lib/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/OHSU-OCTRI/notification-lib/compare/v0.1.1...v0.2.0
[0.1.1]: https://source.ohsu.edu/OCTRI-Apps/compass/compare/v0.1.0...v0.1.1
[0.1.0]: https://source.ohsu.edu/OCTRI-Apps/compass/tree/v0.1.0
