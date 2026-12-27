# Pre-Registration v1.3.1 and Resident Services v1.3.2

**Release Version:** Pre-Registration v1.3.1 & Resident Services v1.3.2

**Release Type:** Patch Release

**Release Date:** <mark style="color:red;">**Coming Soon**</mark>!

#### Overview

This release strengthens the protection of personally identifiable information (PII) across [Pre-Registration](https://docs.mosip.io/1.2.0/id-lifecycle-management/identity-issuance/pre-registration/overview) and [Resident Services](https://docs.mosip.io/1.2.0/id-lifecycle-management/identity-management/resident-services).

In Pre-Registration, applicant records are now associated with a UUID instead of storing plain-text email addresses or phone numbers in ownership fields. The original identifiers are retained in encrypted form, and sensitive information is masked in application logs.

In Resident Services, additional ownership validation ensures that an event ID belongs to the authenticated resident before allowing actions such as downloading, pinning, or cancelling an event. Additionally, the user's IP address is no longer stored.

The release also restores Resident login compatibility with **eSignet 1.8.0** and migrates partner lookups to the updated Partner Management Services (PMS) API. It also includes the necessary changes to support **PMS 1.3.0 and above**, with PMS 1.3.1 planned as a subsequent release.

#### Major Highlights / Features

* **PII Protection in Pre-Registration:** Replaces applicants' email addresses or phone numbers in ownership fields with UUIDs. The original identifiers are stored in encrypted form, and sensitive identifiers are masked in application logs.
* **eSignet 1.8.0 Support:** Restores Resident login compatibility by supporting login tokens signed using PS256 and introducing a unique identifier (jti) for each signed login request.
* **Updated Partner Management API:** Replaces the deprecated /partners API with /admin-partners/v2 to address partner lookup failures, including 504 Gateway Timeout errors. The updated Resident Services version is compatible with PMS 1.3.0 and above.
* **Test Automation Updates:** Extends API test rigs to cover the newly introduced security validations and eSignet 1.8.0 login compatibility.

#### Upgrade and Deployment Notes

Before upgrading, ensure that you take backups of the mosip\_prereg and mosip\_resident databases.

The following steps and considerations must be addressed during the upgrade:

1.  **Execute Database Upgrade Scripts:**\
    Run the respective database upgrade scripts:

    * Pre-Registration: 1.3.0\_to\_1.3.1\_upgrade.sql
    * Resident Services: 1.3.2\_to\_1.3.3\_upgrade.sql

    Both scripts clear existing OTP records. Consequently, users may need to request new OTPs to continue their transactions. If existing data is archived as part of the upgrade, ensure that the archived data is securely handled and protected.
2. **Configure PII Backward Compatibility:**\
   The mosip.prereg.pii.backward.compatibility property must be configured.
   * Set it to true if existing Pre-Registration applications are present.
   * Set it to false only for fresh installations or after all existing records have been migrated.
3.  **Pre-Registration Rollback Consideration:**\
    **Do not execute the Pre-Registration rollback script independently after version 1.3.1 has been used.**

    The rollback script deletes the mapping between UUIDs and the original identifiers. As a result, applicants may lose access to their existing records.
4. **Resident Services API Error Handling:**\
   API clients must account for the new error code RES-SER-511, which is returned when an event ID does not belong to the authenticated resident.
5. **Registration Centre Booking Access:**\
   With the updated configuration, users with the INDIVIDUAL role can no longer retrieve a registration centre's booking list. Ensure that API consumers and integrations account for this access restriction.
6.  **Resident Portal and Onboarding Configuration:**\
    As part of the Resident Portal deployment and onboarding process, manually complete the steps described in the [Auth Partner Onboarding Guide](https://docs.mosip.io/1.2.0/id-lifecycle-management/support-systems/partner-management-services/functional-overview/end-user-guide).

    **Important:** This onboarding activity is a manual deployment step and must be completed as part of the deployment process.

#### Bug Fixes

| JIRA                                                                 | Description                                               |
| -------------------------------------------------------------------- | --------------------------------------------------------- |
| [MOSIP-44379](https://mosip.atlassian.net/browse/MOSIP-44379)        | Encrypting PII data in Pre-Registration in DB             |
| [issues-1147](https://github.com/mosip/pre-registration/issues/1147) | API test rig update for the Pre-Registration security fix |

| [MOSIP-41105](https://mosip.atlassian.net/browse/MOSIP-41105)         | User IP address stored in the Resident Services DB                                                                               |
| --------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| [MOSIP-41047](https://mosip.atlassian.net/browse/MOSIP-41047)         | Resident Services cookies set without the secure flag                                                                            |
| [MOSIP-44279](https://mosip.atlassian.net/browse/MOSIP-44279)         | Verification of the JTI implementation                                                                                           |
| [MOSIP-44737](https://mosip.atlassian.net/browse/MOSIP-44737)         | Resident Services updated to use the new Partner Manager API, replacing the deprecated /partners endpoint that caused 504 errors |
| [issues-1704](https://github.com/mosip/resident-services/issues/1704) | Security findings fixed in Resident Services                                                                                     |
| [issues-1702](https://github.com/mosip/resident-services/issues/1702) | Automation test cases added to validate the Resident Services security fixes                                                     |
| [issues-1691](https://github.com/mosip/resident-services/issues/1691) | Support for eSignet 1.8.0 (PS256 token signing)                                                                                  |
| [issues-1681](https://github.com/mosip/resident-services/issues/1681) | Resident login automation failures due to missing eSignet CSRF token                                                             |
| [issues-1679](https://github.com/mosip/resident-services/issues/1679) | Resident Services pointing to eSignet 1.8.0 fails with 400 Bad Request                                                           |

#### Repositories Released

| Repository        | Tags                                                             |
| ----------------- | ---------------------------------------------------------------- |
| Pre-Registration  | [v1.3.1](https://github.com/mosip/pre-registration/tree/v1.3.1)  |
| Resident Services | [v1.3.](https://github.com/mosip/resident-services/tree/v1.3.2)3 |
| Resident UI       | [v0.9.2](https://github.com/mosip/resident-ui/tree/v0.9.2)       |
| MOSIP Config      | v1.3.3                                                           |

#### Compatible Platform/Module

The following table outlines the modules that Pre-Registration v1.3.1 and Resident Services v1.3.2 are designed to work with.

| Platform/ Module            | Version          |
| --------------------------- | ---------------- |
| eSignet                     | v1.8.0           |
| Partner Management Services | v1.3.1 (planned) |
| MOSIP OpenID Bridge         | v1.3.2           |
| aptest-commons              | v1.8.0           |
| DSL                         | v1.5.1           |

#### Documentation

* [Feature Documentation - Pre-Registration](https://docs.mosip.io/1.2.0/id-lifecycle-management/identity-issuance/pre-registration/overview)
* [Feature Documentation - Resident Services](https://docs.mosip.io/1.2.0/id-lifecycle-management/identity-management/resident-services)
* [API Documentation - Pre-Registration Booking](https://mosip.github.io/documentation/1.2.0/pre-registration-booking-service.html)
