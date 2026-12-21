## YYYY-MM-DD v3.7.0

### Stories
* [MODEXPS-323](https://folio-org.atlassian.net/browse/MODEXPS-323) Add `GET /data-export-spring/effective-configs` to return the export configurations that match the config criteria; Claims configurations match by acquisition method; optional `scheduled` filter
* Publish Kafka domain events (CREATE/UPDATE) for Export Configuration changes on `folio.ALL.data-export.config` with structural credential redaction
* [MODEXPS-316](https://folio-org.atlassian.net/browse/MODEXPS-316) Add `POST /data-export-spring/configs/{id}/execute` to run an Ordering EDIFACT orders export configuration for given PO lines (interface `data-export-spring` 2.1)
* [MODEXPW-638](https://folio-org.atlassian.net/browse/MODEXPW-638) Add custom-fields read permission for the order email export
* [MODEXPW-642](https://folio-org.atlassian.net/browse/MODEXPW-642) Update folio-export-common: bcc email field and EDI email-format validation
* [MODEXPW-635](https://folio-org.atlassian.net/browse/MODEXPW-635) Add request permissions to retrieve user and contributor name types
* [MODEXPW-625](https://folio-org.atlassian.net/browse/MODEXPW-625) Send the export by email

### Bug fixes
* [MODEXPS-328](https://folio-org.atlassian.net/browse/MODEXPS-328) Remove the schedule when an Ordering integration is changed to Claiming; scheduled runs of a non-Ordering configuration unschedule themselves
* [MODEXPW-669](https://folio-org.atlassian.net/browse/MODEXPW-669) Validate `poLineIds` and `claimPieceIds` as UUIDs in export configs, jobs and `POST /configs/{id}/execute`
* [MODEXPS-326](https://folio-org.atlassian.net/browse/MODEXPS-326) Show "Comma-Separated Values (CSV)" as output type of CSV orders export jobs
* [MODEXPS-322](https://folio-org.atlassian.net/browse/MODEXPS-322) Allow default EDI configuration without vendor account numbers

### Technical tasks
* [MODEXPS-311](https://folio-org.atlassian.net/browse/MODEXPS-311) Share validation logic between Claims and EDIFACT order parameter validators

## 2026-11-12 v3.6.2

[Full Changelog](https://github.com/folio-org/mod-data-export-spring/compare/v3.6.1...v3.6.2)

### Technical tasks
* [MODEXPS-321](https://folio-org.atlassian.net/browse/MODEXPS-321) Trillium CSP#1 - Upgrade to SpringBoot 4.1
* [MODEXPS-318](https://folio-org.atlassian.net/browse/MODEXPS-318) Add DeployConfig.json (ADR-0013 Configuration Management)

## 2026-05-19 v3.6.1

[Full Changelog](https://github.com/folio-org/mod-data-export-spring/compare/v3.6.0...v3.6.1)

### Bug fixes
[MODEXPS-312](https://folio-org.atlassian.net/browse/MODEXPS-312) Export Manager Search & filter pane fails if there are records in db `_mod_data_export_spring.job` with type BULK_EDIT_IDENTIFIERS or BULK_EDIT_UPDATE

## 2026-04-16 v3.6.0

[Full Changelog](https://github.com/folio-org/mod-data-export-spring/compare/v3.5.0...v3.6.0)

### Stories
[MODEXPW-624](https://folio-org.atlassian.net/browse/MODEXPW-624) [Bursar] Support dry-run exports (export without transferring accounts)
[MODEXPW-611](https://folio-org.atlassian.net/browse/MODEXPW-611) Remove mod-configuration usage to get tenant addresses
[MODEXPW-595](https://folio-org.atlassian.net/browse/MODEXPW-595) Use mod-settings to get Language & locale setting selections
[MODEXPS-308](https://folio-org.atlassian.net/browse/MODEXPS-308) Migrate_configuration_data_to_settings.ftl cannot read mod_configuration db table
[MODEXPS-301](https://folio-org.atlassian.net/browse/MODEXPS-301) Implement migration script to populate newly created configs table
[MODEXPS-298](https://folio-org.atlassian.net/browse/MODEXPS-298) Allow user to store job deletion intervals
[MODEXPS-297](https://folio-org.atlassian.net/browse/MODEXPS-297) Remove Bulk edit job references
[MODEXPS-296](https://folio-org.atlassian.net/browse/MODEXPS-296) Introduce table to store configs and adjust ConfigsController to use it
[MODORDSTOR-448](https://folio-org.atlassian.net/browse/MODORDSTOR-448) Make user limit as string field & apply migration

### Bug fixes
[MODEXPS-289](https://folio-org.atlassian.net/browse/MODEXPS-289) EDIFACT Order export jobs are being deleted every 7 days
[MODEXPS-290](https://folio-org.atlassian.net/browse/MODEXPS-290) data-export-spring/configs returning bad json
[MODEXPS-287](https://folio-org.atlassian.net/browse/MODEXPS-287) Ramsons SP#3 - MARC authority headings updates (CSV) report and Failed updates: linked bibliographic fields (CSV) Reports fails when tenant language set to Spanish or any language that has these labels translated.
[MODEXPS-290](https://folio-org.atlassian.net/browse/MODEXPS-290) data-export-spring/configs returning bad json

### Technical tasks
[MODEXPW-588](https://folio-org.atlassian.net/browse/MODEXPW-588) Move mod-data-export-spring, mod-data-export-worker and folio_export-manager from app-platform-complete due to their dependency on app-acquisitions interfaces
[MODEXPS-305](https://folio-org.atlassian.net/browse/MODEXPS-305) Use GET/PUT /tenant-addresses to work with tenant addresses
[MODEXPS-304](https://folio-org.atlassian.net/browse/MODEXPS-304) mod-data-export-spring: Use GitHub Workflows for Maven
[MODEXPS-302](https://folio-org.atlassian.net/browse/MODEXPS-302) Upgrade module to SpringBoot4.0 and Spring7.0
[MODEXPS-294](https://folio-org.atlassian.net/browse/MODEXPS-294) Setup dependabot for your module

## 2024-10-30 v3.5.0

[Full Changelog](https://github.com/folio-org/mod-data-export-spring/compare/v3.4.3...v3.5.0)

### Stories
* [MODEXPS-286](https://issues.folio.org/browse/MODEXPS-286) Create migration  to populate integration type 'Ordering' for an existing jobs
* [MODEXPS-277](https://issues.folio.org/browse/MODEXPS-277) Adjust Edi Orders export schema to support Claiming type
* [MODEXPS-273](https://issues.folio.org/browse/MODEXPS-273) Add claiming job type

### Technical tasks
* [MODEXPW-529](https://issues.folio.org/browse/MODEXPW-529) Create CSV file for claims
* [MODEXPS-283](https://issues.folio.org/browse/MODEXPS-283) Update to mod-data-export-spring Java 21
* [MODEXPS-278](https://issues.folio.org/browse/MODEXPS-278) Update permissions for mod-feesfines

### Bug fixes
* [MODEXPS-282](https://issues.folio.org/browse/MODEXPS-282) Existing export methods are not displayed in the dropdown on "Search & filter" pane in "Export manager"
* [MODEXPS-280](https://issues.folio.org/browse/MODEXPS-280) Upgrade Spring Boot and Kafka fixing vulnerabilities

## 2024-11-15 v3.4.1

[Full Changelog](https://github.com/folio-org/mod-data-export-spring/compare/v3.4.0...v3.4.1)

### Bug fixes
* [MODEXPS-275](https://issues.folio.org/browse/MODEXPS-275) Missing interface dependencies in module descriptor

## 2024-10-30 v3.4.0

[Full Changelog](https://github.com/folio-org/mod-data-export-spring/compare/v3.3.0...v3.4.0)

### Stories
* [EUREKA-225](https://issues.folio.org/browse/EUREKA-225) Update module descriptors to use the "metadata" field
* [FOLIO-4087](https://issues.folio.org/browse/FOLIO-4087) RMB & Spring upgrades (all modules)

### Technical tasks
* [MODEXPS-269](https://issues.folio.org/browse/MODEXPS-269) inventory API version update
* [MODEXPS-268](https://issues.folio.org/browse/MODEXPS-268) Review and cleanup Module Descriptors for mod-data-export-spring

### Bug fixes
* [MODEXPS-270](https://issues.folio.org/browse/MODEXPS-270) Fix org.bouncycastle:bcprov-jdk18on:1.72 vulnerabilities
* [MODEXPS-267](https://issues.folio.org/browse/MODEXPS-267) SYSTEM_USER env var is not taking affect

## 2024-06-19 v3.3.0

[Full Changelog](https://github.com/folio-org/mod-data-export-spring/compare/v3.2.2...v3.3.0)

### Bug fixes
* [EUREKA-48](https://folio-org.atlassian.net/browse/EUREKA-48) EDIFACT order export job does not run in scheduled time

## 2024-03-19 v3.2.0

[Full Changelog](https://github.com/folio-org/mod-data-export-spring/compare/v3.1.0...v3.2.0)

### Bug fixes
* [MODEXPS-256](https://folio-org.atlassian.net/browse/MODEXPS-256) Update submodule folio-export-common to latest commit (735653a)

### Technical tasks
* [MODEXPS-255](https://folio-org.atlassian.net/browse/MODEXPS-255) User schema update
* [MODEXPS-253](https://folio-org.atlassian.net/browse/MODEXPS-253) mod-data-export-spring: spring upgrade
* [MODEXPS-251](https://folio-org.atlassian.net/browse/MODEXPS-251) Delete sensitive information from the log
* [MODEXPS-243](https://folio-org.atlassian.net/browse/MODEXPS-243) Enable "Hourly" and “Monthly” EDI export scheduling frequency options

## 2024-02-27 v3.0.3

[Full Changelog](https://github.com/folio-org/mod-data-export-spring/compare/v3.0.2...v3.0.3)

### Bug fixes
* [MODEXPS-248](https://issues.folio.org/browse/MODEXPS-248) Spring Boot 3.1.8, Kafka 3.6.1, folio-spring-base 7.2.2

## 2024-02-02 v3.1.0

[Full Changelog](https://github.com/folio-org/mod-data-export-spring/compare/v3.0.2...v3.1.0)

### Features
* [MODEXPS-240](https://issues.folio.org/browse/MODEXPS-240) Make system user usage optional

**Purpose of this release:**
The ability to optionally disable system user creation/mgmt/use is required in order to allow for system users to be specified declaratively in module descriptors.  These users would instead be created and assigned appropriate privileges by mgr-tenant-entitlements.

## 2023-11-08 v3.0.2

[Full Changelog](https://github.com/folio-org/mod-data-export-spring/compare/v3.0.1...v3.0.2)

### Technical tasks
* [MODEXPS-236](https://issues.folio.org/browse/MODEXPS-236) mod-data-export-spring: spring upgrade

## 2023-11-03 v3.0.1

[Full Changelog](https://github.com/folio-org/mod-data-export-spring/compare/v3.0.0...v3.0.1)

### Stories
* [MODEXPS-167](https://issues.folio.org/browse/MODEXPS-167) Implement refresh token rotation

## 2023-10-12 v3.0.0

[Full Changelog](https://github.com/folio-org/mod-data-export-spring/compare/v2.0.2...v3.0.0)

### Technical tasks
* [MODEXPS-224](https://issues.folio.org/browse/MODEXPS-224) Enable API-related GitHub Workflows, replace those Jenkins stages
* [MODEXPS-218](https://issues.folio.org/browse/MODEXPS-218) Remove feature flag and old edifact scheduling code
* [MODEXPS-211](https://issues.folio.org/browse/MODEXPS-211) Migrate to folio-spring-support v7.0.0
* [MODEXPS-199](https://issues.folio.org/browse/MODEXPS-199) Update mod-data-export-spring to folio-spring-base v6.1.0
* [MODEXPS-74](https://issues.folio.org/browse/MODEXPS-74) Logging improvement

### Stories
* [MODEXPS-233](https://issues.folio.org/browse/MODEXPS-233) Allow Tenant Collection Topics
* [MODEXPS-221](https://issues.folio.org/browse/MODEXPS-221) Deletion Of Old Jobs from Job Table
* [MODEXPS-217](https://issues.folio.org/browse/MODEXPS-217) Migration of existing jobs to quartz on module upgrade for Bursar
* [MODEXPS-216](https://issues.folio.org/browse/MODEXPS-216) Edifact Scheduling final updates: tuning configuration, docs update
* [MODEXPS-213](https://issues.folio.org/browse/MODEXPS-213) Reimplementation of Bursar Scheduling to use Quartz
* [MODEXPS-210](https://issues.folio.org/browse/MODEXPS-210) Implement logic for tenant disabling for quartz scheduling
* [MODEXPS-209](https://issues.folio.org/browse/MODEXPS-209) Edifact Orders Export quartz scheduling testing
* [MODEXPS-205](https://issues.folio.org/browse/MODEXPS-205) Migration of existing jobs to quartz on module upgrade
* [MODEXPS-204](https://issues.folio.org/browse/MODEXPS-204) Add possibility to run jobs without 'module enable' for tenant call
* [MODEXPS-203](https://issues.folio.org/browse/MODEXPS-203) Reimplementation of Edifact Scheduling to use Quartz
* [MODEXPS-185](https://issues.folio.org/browse/MODEXPS-185) Prepare initial setup for introducing Quartz as a scheduler in mod-data-export-spring
* [MODEXPS-167](https://issues.folio.org/browse/MODEXPS-167) Implement refresh token rotation
* [MODEXPS-240](https://issues.folio.org/browse/MODEXPS-240) Make system user usage optional

### Bug fixes
* [MODEXPS-226](https://issues.folio.org/browse/MODEXPS-226) Invalid system user credentials usage
* [MODEXPS-191](https://issues.folio.org/browse/MODEXPS-191) Sorting by export method resets search
* [MODEXPS-175](https://issues.folio.org/browse/MODEXPS-175) Weekly exports are ran according to both the new and the previous (not active) schedule

## 2023-07-20 v2.0.2

## 2023-02-24 v2.0.0

[Full Changelog](https://github.com/folio-org/mod-data-export-spring/compare/v1.5.3...v2.0.0)

### Technical tasks
* [MODEXPS-187](https://issues.folio.org/browse/MODEXPS-187) Authority control: add new export type
* [MODEXPS-181](https://issues.folio.org/browse/MODEXPS-181) mockserver 5.14.0 for arm64 support
* [MODEXPS-177](https://issues.folio.org/browse/MODEXPS-177) Update the module to Spring boot v3.0.0 and identify issues.
* [MODEXPS-163](https://issues.folio.org/browse/MODEXPS-163) Logging improvement - Configuration

## 2022-10-20 v1.5.0

[Full Changelog](https://github.com/folio-org/mod-data-export-spring/compare/v1.4.0...v1.5.0)

### Stories
* [MODEXPS-157](https://issues.folio.org/browse/MODEXPS-157) Implement Re-send EDIFACT export logic
* [MODEXPS-141](https://issues.folio.org/browse/MODEXPS-141) Bulk edit: holdings locations - Update submodule
* [MODEXPS-140](https://issues.folio.org/browse/MODEXPS-140) Order export job should not be rerun for deleted integration methods
* [MODEXPS-63](https://issues.folio.org/browse/MODEXPS-63) Implement download logic from MINIO for Download export file

### Technical tasks
* [MODEXPS-159](https://issues.folio.org/browse/MODEXPS-159) mod-data-export-spring: spring upgrade
* [MODEXPS-130](https://issues.folio.org/browse/MODEXPS-130) Supports users interface version 15.3, 16.0

## 2022-07-08 v1.4.0

[Full Changelog](https://github.com/folio-org/mod-data-export-spring/compare/v1.3.0...v1.4.0)

### Technical tasks
* [MODEXPS-114](https://issues.folio.org/browse/MODEXPS-114) Migrate to new progress json schema
* [MODEXPS-79](https://issues.folio.org/browse/MODEXPS-79) Update folio-export-common schemas
* [MODEXPS-73](https://issues.folio.org/browse/MODEXPS-73) mod-data-export-spring: folio-spring-base v4.1.0 update

### Stories
* [MODEXPS-107](https://issues.folio.org/browse/MODEXPS-107) Add migration test InstallUpgradeIT
* [MODEXPS-106](https://issues.folio.org/browse/MODEXPS-106) Update folio-export-common schemas
* [MODEXPS-103](https://issues.folio.org/browse/MODEXPS-103)  Improve error handling if provided data from EDIFACT export configuration has incorrect format
* [MODEXPS-94](https://issues.folio.org/browse/MODEXPS-94) Export eHoldings: ability to create export jobs
* [MODEXPS-39](https://issues.folio.org/browse/MODEXPS-39) Improve scheduling logic
* [MODEXPS-21](https://issues.folio.org/browse/MODEXPS-21) Remove gen_random_uuid(), it fails in pgpool native replication

### Bug fixes
* [MODEXPS-124](https://issues.folio.org/browse/MODEXPS-124) Bursar scheduling - Morning Glory work

## 2022-06-08 v1.3.5

[Full Changelog](https://github.com/folio-org/mod-data-export-spring/compare/v1.3.4...v1.3.5)

### Bug fixes
* [MODEXPS-116](https://issues.folio.org/browse/MODEXPS-116) Release 1.3.5 fixing ZipException on 64-bit systems (Lotus HF#1)

No module code changes. The base Docker container has been fixed.

## 2022-04-18 v1.3.4

[Full Changelog](https://github.com/folio-org/mod-data-export-spring/compare/v1.3.3...v1.3.4)

### Bug fixes
* [MODEXPS-95](https://issues.folio.org/browse/MODEXPS-95) Authtoken required

## 2022-04-15 v1.3.3

[Full Changelog](https://github.com/folio-org/mod-data-export-spring/compare/v1.3.2...v1.3.3)

### Bug fixes
* [MODEXPS-91](https://issues.folio.org/browse/MODEXPS-91) Scheduled Job is not saved in the Lotus Bugfest Database

## 2022-04-10 v1.3.2

[Full Changelog](https://github.com/folio-org/mod-data-export-spring/compare/v1.3.1...v1.3.2)

### Bug fixes
* [MODEXPS-90](https://issues.folio.org/browse/MODEXPS-90) Fix issue with permissions for EDIFACT manual orders export


## 2022-04-10 v1.3.1

[Full Changelog](https://github.com/folio-org/mod-data-export-spring/compare/v1.3.0...v1.3.1)

### Bug fixes
* [MODEXPS-70](https://issues.folio.org/browse/MODEXPS-70) Fix issue with EDIFACT Job hour scheduling after mod-data-export-spring restart or update
* [MODEXPS-82](https://issues.folio.org/browse/MODEXPS-82) Fix issue with permissions for EDIFACT orders export

## 2022-03-03 v1.3.0

[Full Changelog](https://github.com/folio-org/mod-data-export-spring/compare/v1.2.1...v1.3.0)

### Technical tasks
* [MODEXPS-66](https://issues.folio.org/browse/MODEXPS-66) mod-data-export-spring: folio-spring-base v3 update

### Stories
* [MODEXPS-37](https://issues.folio.org/browse/MODEXPS-37) Add a new export type
* [MODEXPS-40](https://issues.folio.org/browse/MODEXPS-40) Create schema to support EDI order export functionality
* [MODEXPS-41](https://issues.folio.org/browse/MODEXPS-41) Refactor existing approach to store configuration for Schedulers based on "export type"
* [MODEXPS-43](https://issues.folio.org/browse/MODEXPS-43) Add new export type
* [MODEXPS-47](https://issues.folio.org/browse/MODEXPS-47) Reuse common schemas
* [MODEXPS-48](https://issues.folio.org/browse/MODEXPS-48) Remove expired files
* [MODEXPS-54](https://issues.folio.org/browse/MODEXPS-54) Implement scheduling of the EDIFACT orders export
* [MODEXPS-61](https://issues.folio.org/browse/MODEXPS-61) User creation fails due to lack of permissions

### Bug fixes
* [MODEXPS-59](https://issues.folio.org/browse/MODEXPS-59) Fix several tenants usage errors for data export process
* [MODEXPS-68](https://issues.folio.org/browse/MODEXPS-68) Schedule date not saving correctly
* [MODEXPS-67](https://issues.folio.org/browse/MODEXPS-67) Missing require on circulation-logs

## 2021-11-10 v1.2.0

### Stories

* [MODEXPS-26](https://issues.folio.org/browse/MODEXPS-26) Scheduling export job doesn't work anymore
* [MODEXPS-29](https://issues.folio.org/browse/MODEXPS-29) mod-data-export-spring: folio-spring-base v2 update
* [MODEXPS-34](https://issues.folio.org/browse/MODEXPS-34) Rename JobRepository to avoid conflicts with springframework

## 2021-08-06 v1.1.3
* [MODEXPS-24](https://issues.folio.org/browse/MODEXPS-24) Kafka topic created with incorrect ENV and tenantId combination

## 2021-07-05 v1.1.2
 * [MODEXPS-23](https://issues.folio.org/browse/MODEXPS-23) MODEXPS-23 Enable mutiowner mapping feature

## 2021-07-05 v1.1.1
 * [MODEXPS-19](https://issues.folio.org/browse/MODEXPS-19) Update topics to use ENV configuration in naming
 * [MODEXPS-22](https://issues.folio.org/browse/MODEXPS-22) Data export job status, start/end time not updated

## 2021-06-18 v1.1.0
 * No changes since last release.

## 2021-05-14 v1.0.5
 * [MODEXPS-12](https://issues.folio.org/browse/MODEXPS-12) Add standard health check endpoint

## 2021-05-06 v1.0.4
 * [MODEXPS-17](https://issues.folio.org/browse/MODEXPS-17) Username and password expressed in plain text in module logs

## 2021-04-19 v1.0.3
 * [MODEXPS-15](https://issues.folio.org/browse/MODEXPS-15) Kafka connection does not start without tenant registration

## 2021-04-12 v1.0.2
 * [MODEXPS-9](https://issues.folio.org/browse/MODEXPS-9) Precreated user can't login because has no permissions
 * [MODEXPS-10](https://issues.folio.org/browse/MODEXPS-10) Enhance fees/fines bursar report settings
 * [MODEXPS-13](https://issues.folio.org/browse/MODEXPS-13) Kafka topics aren't created automatically

## 2021-03-18 v1.0.1
 * First module release

## 2021-01-29 v0.0.1
 * Initial module setup
