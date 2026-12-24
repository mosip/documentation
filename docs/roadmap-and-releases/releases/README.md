---
description: Please refer below for all the latest release details ✨
icon: book-open
---

# Releases

See the [Versioning Policy](versioning-policy.md) for release naming and the [MOSIP Support Policy](../../general/support-policy.md) for support information. For releases before 1.2.0, see the [older releases](https://docs.mosip.io/1.1.5/mosip-releases).

<details>

<summary><strong>How should you read this 'Releases Home Page'</strong></summary>

### How to read this 'Releases Home Page'

Each platform card brings together information about a platform release and other releases published around it.

<figure><img src="../../.gitbook/assets/releases-segregation.png" alt=""><figcaption></figcaption></figure>

* **Prerelease:** Beta and release candidate versions made available before the final platform release. They let adopters explore and test changes as the release takes shape. They are listed here for reference; they are not separate final platform releases or required steps for adopting the final version.
* **Included in This Release:** View the repository versions listed for the platform release.
* **Updates After This Release:** View separately released updates to platform modules.
* **Others:** View releases of separate modules and tools, such as Android Registration Client, Partner Management System, DSL, and Infra.

The last two tabs group releases by date: from the platform release date until the next platform release, or since the release date for the latest platform. A listing does not, by itself, mean that a release is included in or compatible with that platform version, or that you need to adopt it. Check the linked release notes and upgrade guidance for your setup.

**Kind of update**: The **Kind** column helps you identify what was released:

* **Platform module:** An update to a part of MOSIP that also appears in platform releases.
* **Separate module:** A module with its own release line, such as Android Registration Client or Partner Management System.
* **Tooling:** Tools for testing or deploying MOSIP, such as API Test Commons, DSL, or Infra.

**Note**: Where shown, **Next platform release ships** identifies versions listed in the next platform release. These may differ from the versions in the separately published release.

</details>

{% hint style="info" icon="layer-group" %}
#### MOSIP Platform v1.2.1.1 <a href="#latest-releases" id="latest-releases"></a>

**23 Sep 2026** · Platform release · Major · <mark style="background-color:blue;">Latest platform</mark> <mark style="background-color:purple;">LTS</mark>

Performance, stability and resource optimisation across the Registration Processor pipeline.

<a href="v1.2.1.1/" class="button primary">View platform release</a>
{% endhint %}

{% tabs %}
{% tab title="Prerelease" icon="flask" %}
* [v1.2.1.1-RC.1](v1.2.1.1-rc.1/) (1 Jun 2026)
{% endtab %}

{% tab title="Included in This Release" icon="cubes" %}
Refer to the [v1.2.1.1 release notes](v1.2.1.1/) for details, including [repositories released](v1.2.1.1/#repositories-released) and [compatible modules](v1.2.1.1/#compatible-modules).

<details>

<summary><strong>Repositories shipped with v1.2.1.1 (19)</strong></summary>

| Repository           | Version                                                             |
| -------------------- | ------------------------------------------------------------------- |
| mosip-config         | [v1.3.1](https://github.com/mosip/mosip-config/tree/v1.3.1)         |
| mosip-data           | [v1.3.2](https://github.com/mosip/mosip-data/tree/v1.3.2)           |
| commons              | [v1.3.1](https://github.com/mosip/commons/tree/v1.3.1)              |
| khazana              | [v1.3.2](https://github.com/mosip/khazana/tree/v1.3.2)              |
| keymanager           | [v1.4.1](https://github.com/mosip/keymanager/tree/v1.4.1)           |
| registration         | [v1.3.1](https://github.com/mosip/registration/tree/v1.3.1)         |
| mosip-ref-impl       | [v1.3.1](https://github.com/mosip/mosip-ref-impl/tree/v1.3.1)       |
| id-repository        | [v1.3.1](https://github.com/mosip/id-repository/tree/v1.3.1)        |
| id-authentication    | [v1.3.1](https://github.com/mosip/id-authentication/tree/v1.3.1)    |
| mosip-mock-services  | [v1.3.1](https://github.com/mosip/mosip-mock-services/tree/v1.3.1)  |
| packet-manager       | [v1.3.1](https://github.com/mosip/packet-manager/tree/v1.3.1)       |
| durian               | [v1.3.1](https://github.com/mosip/durian/tree/v1.3.1)               |
| audit-manager        | [v1.3.2](https://github.com/mosip/audit-manager/tree/v1.3.2)        |
| biosdk-services      | [v1.3.1](https://github.com/mosip/biosdk-services/tree/v1.3.1)      |
| websub               | [v1.3.2](https://github.com/mosip/websub/tree/v1.3.2)               |
| artifactory-ref-impl | [v1.3.2](https://github.com/mosip/artifactory-ref-impl/tree/v1.3.2) |
| infra                | [v0.3.1](https://github.com/mosip/infra/tree/v0.3.1)                |
| k8s-infra            | [v1.2.1.3](https://github.com/mosip/k8s-infra/tree/v1.2.1.3)        |
| mosip-infra          | [v1.2.1.1](https://github.com/mosip/mosip-infra/tree/v1.2.1.1)      |

</details>

<details>

<summary><strong>Compatible modules (5)</strong></summary>

| Module                      | Compatible version                                                             |
| --------------------------- | ------------------------------------------------------------------------------ |
| partner-management-services | [v1.2.2.3](https://github.com/mosip/partner-management-services/tree/v1.2.2.3) |
| resident-ui                 | [v0.9.0](https://github.com/mosip/resident-ui/releases/tag/v0.9.0)             |
| eSignet                     | [v1.4.1](https://github.com/mosip/esignet/tree/v1.4.1)                         |
| registration-client         | [v1.2.0.2](https://github.com/mosip/registration-client/tree/v1.2.0.2)         |
| mosip-automation-test       | [v1.4.0](https://github.com/mosip/mosip-automation-tests/tree/v1.4.0)          |

</details>
{% endtab %}

{% tab title="Updates After This Release (3)" icon="puzzle-piece-simple" %}
**Released separately after v1.2.1.1 (3 releases) · 23 Sep 2026 – Present**

<table><thead><tr><th width="96.18359375">Date</th><th width="121.71875">Release</th><th width="96.48046875">Type</th><th width="99.5859375">Kind</th><th>Description</th></tr></thead><tbody><tr><td>27 Nov 2026</td><td><a href="id-repository-v1.3.2/">ID Repository v1.3.2</a></td><td><mark style="background-color:green;">Patch</mark></td><td>Platform module</td><td>Fixes anonymous profile data, configuration and infrastructure issues. The release notes list compatibility with MOSIP v1.2.1.1.</td></tr><tr><td>12 Nov 2026</td><td><a href="id-repository-v1.2.3.1/">ID Repository v1.2.3.1</a></td><td><mark style="background-color:green;">Patch</mark></td><td>Platform module</td><td>Fixes anonymous profile and UIN history data issues. The release notes list compatibility with MOSIP v1.2.0.2.</td></tr><tr><td>28 Sep 2026</td><td><a href="resident-services-v1.3.2.md">Resident Services v1.3.2</a></td><td><mark style="background-color:green;">Patch</mark></td><td>Platform module</td><td>Fixes OTP handling in the API test rig and adds 43 automated test cases.</td></tr></tbody></table>
{% endtab %}

{% tab title="Others (2)" icon="screwdriver-wrench" %}
**Released separately after v1.2.1.1 (2 releases) · 23 Sep 2026 – Present**

| Date        | Release                                                                   | Type              | Kind            | Description                                                                                            |
| ----------- | ------------------------------------------------------------------------- | ----------------- | --------------- | ------------------------------------------------------------------------------------------------------ |
| 21 Nov 2026 | [Partner Management Service 1.3.0](partner-management-service-1.3.0/)     |                   | Separate module | Adds online verification partner onboarding and API enhancements.                                      |
| 11 Nov 2026 | [Android Registration Client v1.2.0](android-registration-client-v1.2.0/) | Developer Release | Separate module | Adds registration centre remapping and separate master data and pre-registration data synchronisation. |
{% endtab %}
{% endtabs %}

***

{% hint style="info" icon="layer-group" %}
#### MOSIP Platform v1.2.1.0

**26 Dec 2025** · Platform release · Major · <mark style="background-color:purple;">LTS</mark>

Stable, production-ready migration from Java 11 to Java 21, consolidating the 1.2.1.0 beta cycle.

[View platform release →](v1.2.1.0/)
{% endhint %}

{% tabs %}
{% tab title="Prerelease" icon="flask" %}
* [1.2.1.0-beta.1 Part 4](1.2.1.0-beta.1-part-4/) (10 Jul 2025)
* [1.2.1.0-beta.1 Part 3](1.2.1.0-beta.1-part-3.md) (18 Mar 2025)
* [1.2.1.0-beta.1 Part 2](1.2.1.0-beta.1-part-2/) (16 Dec 2024)
* [1.2.1.0-beta.1 Part 1](1.3.0-beta.1-mock-service-and-converters.md) (26 Nov 2024)
{% endtab %}

{% tab title="Included in This Release" icon="cubes" %}
Refer to the [v1.2.1.0 release notes](v1.2.1.0/) for details, including [repositories released](v1.2.1.0/#repositories-released) and the [compatibility matrix](v1.2.1.0/#compatibility-matrix).

<details>

<summary><strong>Repositories shipped with v1.2.1.0 (37)</strong></summary>

| Repository           | Version                                                             |
| -------------------- | ------------------------------------------------------------------- |
| admin-ui             | [v1.3.0](https://github.com/mosip/admin-ui/tree/v1.3.0)             |
| artifactory-ref-impl | [v1.3.0](https://github.com/mosip/artifactory-ref-impl/tree/v1.3.0) |
| admin-services       | [v1.3.0](https://github.com/mosip/admin-services/tree/v1.3.0)       |
| audit-manager        | [v1.3.0](https://github.com/mosip/audit-manager/tree/v1.3.0)        |
| biosdk-client        | [v1.3.0](https://github.com/mosip/biosdk-client/tree/v1.3.0)        |
| commons              | [v1.3.0](https://github.com/mosip/commons/tree/v1.3.0)              |
| id-authentication    | [v1.3.0](https://github.com/mosip/id-authentication/tree/v1.3.0)    |
| id-repository        | [v1.3.0](https://github.com/mosip/id-repository/tree/v1.3.0)        |
| otp-manager          | [v1.3.0](https://github.com/mosip/otp-manager/tree/v1.3.0)          |
| packet-manager       | [v1.3.0](https://github.com/mosip/packet-manager/tree/v1.3.0)       |
| demosdk              | [v1.3.0](https://github.com/mosip/demosdk/tree/v1.3.0)              |
| durian               | [v1.3.0](https://github.com/mosip/durian/tree/v1.3.0)               |
| keymanager           | [v1.3.0](https://github.com/mosip/keymanager/tree/v1.3.0)           |
| mosip-config         | [v1.3.0](https://github.com/mosip/mosip-config/tree/v1.3.0)         |
| captcha              | [v1.3.0](https://github.com/mosip/captcha/tree/v0.1.0)              |
| registration         | [v1.3.0](https://github.com/mosip/registration/tree/v1.3.0)         |
| digital-card-service | [v1.3.0](https://github.com/mosip/digital-card-service/tree/v1.3.0) |
| khazana              | [v1.3.0](https://github.com/mosip/khazana/tree/v1.3.0)              |
| mosip-openid-bridge  | [v1.3.0](https://github.com/mosip/mosip-openid-bridge/tree/v1.3.0)  |
| mosip-ref-impl       | [v1.3.0](https://github.com/mosip/mosip-ref-impl/tree/v1.3.0)       |
| print                | [v1.3.0](https://github.com/mosip/print/tree/v1.3.0)                |
| resident-services    | [v1.3.0](https://github.com/mosip/resident-services/tree/v1.3.0)    |
| websub               | [v1.3.0](https://github.com/mosip/websub/tree/v1.3.0)               |
| mosip-data           | [v1.3.0](https://github.com/mosip/mosip-data/tree/v1.3.0)           |
| k8s-infra            | [v1.2.1.1](https://github.com/mosip/k8s-infra/tree/v1.2.1.1)        |
| keycloak             | [v1.3.0](https://github.com/mosip/keycloak/tree/v1.3.0)             |
| mosip-file-server    | [v1.3.0](https://github.com/mosip/mosip-file-server/tree/v1.3.0)    |
| mosip-helm           | [v1.3.0](https://github.com/mosip/mosip-helm/tree/v1.3.0)           |
| mosip-infra          | [v1.2.1.0](https://github.com/mosip/mosip-infra/tree/v1.2.1.0)      |
| postgres-init        | [v1.3.0](https://github.com/mosip/postgres-init/tree/v1.3.0)        |
| bio-utils            | [v1.3.0](https://github.com/mosip/bio-utils/tree/v1.3.0)            |
| biosdk-services      | [v1.3.0](https://github.com/mosip/biosdk-services/tree/v1.3.0)      |
| converters           | [v1.3.0](https://github.com/mosip/converters/tree/v1.3.0)           |
| mosip-mock-services  | [v1.3.0](https://github.com/mosip/mosip-mock-services/tree/v1.3.0)  |
| nfiq                 | [v0.1.0](https://github.com/mosip/nfiq/tree/v0.1.0)                 |
| pre-registration     | [v1.3.0](https://github.com/mosip/pre-registration/tree/v1.3.0)     |
| pre-registration-ui  | [v1.3.0](https://github.com/mosip/pre-registration-ui/tree/v1.3.0)  |

</details>

<details>

<summary><strong>Compatible modules (5)</strong></summary>

| Module                     | Compatible version                                                             |
| -------------------------- | ------------------------------------------------------------------------------ |
| Partner Management Service | [v1.2.2.2](https://github.com/mosip/partner-management-services/tree/v1.2.2.2) |
| eSignet                    | [v1.4.1](https://github.com/mosip/esignet/tree/v1.4.1)                         |
| Resident Portal - UI       | [v0.9.0](https://github.com/mosip/resident-ui/releases/tag/v0.9.0)             |
| Registration Client        | [v1.2.0.2](https://github.com/mosip/registration-client/tree/v1.2.0.2)         |
| mosip-automation-tests     | [v1.3.0](https://github.com/mosip/mosip-automation-tests/tree/release-1.3.x)   |

</details>
{% endtab %}

{% tab title="Updates After This Release (3)" icon="puzzle-piece-simple" %}
**Released separately after v1.2.1.0 and before v1.2.1.1 (3 releases) · 26 Dec 2025 – 22 Sep 2026**

<table><thead><tr><th width="91.3671875">Date</th><th>Release</th><th width="92.5703125">Type</th><th width="96.30078125">Kind</th><th>Next platform release (v1.2.1.1) ships</th><th>Description</th></tr></thead><tbody><tr><td>28 May 2026</td><td><a href="mosip-component-release-v1.3.1.md">MOSIP Component Release (15 repos) v1.3.1</a></td><td><mark style="background-color:green;">Patch</mark></td><td>Platform module</td><td>v1.3.2 of 5 of the 15: audit-manager, khazana, mosip-data, websub, artifactory-ref-impl</td><td>Corrects invalid licence folder paths across multiple repositories.</td></tr><tr><td>22 Apr 2026</td><td><a href="registration-processor-1.2.1.3-and-id-repository-1.2.3.0/">Registration Processor &#x26; ID Repository 1.2.1.3 &#x26; 1.2.3.0</a></td><td><mark style="background-color:purple;">Major</mark></td><td>Platform module</td><td></td><td>Fixes email handles with underscores and tightens biometric-update validation.</td></tr><tr><td>22 Jan 2026</td><td><a href="id-authentication-1.2.1.3-and-resident-1.2.1.3.md">ID Authentication &#x26; Resident 1.2.1.3</a></td><td><mark style="background-color:green;">Patch</mark></td><td>Platform module</td><td></td><td>Fixes to the Resident and ID Authentication automation scripts for Infra 0.1.0.</td></tr></tbody></table>
{% endtab %}

{% tab title="Others (15)" icon="screwdriver-wrench" %}
**Released separately after v1.2.1.0 and before v1.2.1.1 (15 releases) · 26 Dec 2025 – 22 Sep 2026**

<table><thead><tr><th width="101.1640625">Date</th><th width="151.23828125">Release</th><th width="83.8828125">Type</th><th width="96.109375">Kind</th><th width="114.859375">Next platform release (v1.2.1.1) ships</th><th>Description</th></tr></thead><tbody><tr><td>21 Sep 2026</td><td><a href="api-test-commons-releases/v1.7.0.md">API Test Commons v1.7.0</a></td><td></td><td>Tooling</td><td></td><td>Dynamic ID-schema handling, OTP/SMTP listener reliability and report masking improvements.</td></tr><tr><td>2 Sep 2026</td><td><a href="partner-management-system-1.2.2.4-patch/">Partner Management System 1.2.2.4</a></td><td><mark style="background-color:green;">Patch</mark></td><td>Separate module</td><td></td><td>Stronger automation tests, simpler database upgrade and rollback scripts, SonarCloud fixes.</td></tr><tr><td>3 Aug 2026</td><td><a href="v1.5.0-dsl.md">DSL Orchestrator &#x26; Packet Creator v1.5.0</a></td><td><mark style="background-color:blue;">Minor</mark></td><td>Tooling</td><td></td><td>Improves parallel execution and performance. Tested against Java 21 only.</td></tr><tr><td>28 Jul 2026</td><td><a href="android-registration-client-v1.1.1/">Android Registration Client v1.1.1</a></td><td><mark style="background-color:green;">Patch</mark></td><td>Separate module</td><td></td><td>Code quality, security configuration and maintainability fixes.</td></tr><tr><td>5 Jun 2026</td><td><a href="android-registration-client-v1.1.0/">Android Registration Client v1.1.0</a></td><td><mark style="background-color:blue;">Minor</mark></td><td>Separate module</td><td></td><td>Java 21 support, security hardening and interoperability improvements.</td></tr><tr><td>20 May 2026</td><td><a href="partner-management-system-revamp-1.3.0-beta.5/">Partner Management System Revamp 1.3.0-beta.5</a></td><td><mark style="background-color:orange;">Beta</mark></td><td>Separate module</td><td></td><td>Onboarding for Credential and Manual Adjudication partners; DataShare policy validation.</td></tr><tr><td>20 May 2026</td><td><a href="api-test-commons-releases/v1.6.0.md">API Test Commons v1.6.0</a></td><td></td><td>Tooling</td><td></td><td>Authentication handling, DSL request and response logging, configuration clean-up.</td></tr><tr><td>20 Apr 2026</td><td><a href="v1.2.2.0-dsl.md">DSL Orchestrator &#x26; Packet Creator v1.2.2.0</a></td><td><mark style="background-color:blue;">Minor</mark></td><td>Tooling</td><td></td><td>DSL release for environments running on Java 11.</td></tr><tr><td>10 Apr 2026</td><td><a href="android-registration-client-v1.0.1/">Android Registration Client v1.0.1</a></td><td></td><td>Separate module</td><td></td><td>Less hard-coded configuration, fuller audit logging and security improvements.</td></tr><tr><td>25 Mar 2026</td><td><a href="v1.4.0-dsl.md">DSL Orchestrator &#x26; Packet Creator v1.4.0</a></td><td><mark style="background-color:blue;">Minor</mark></td><td>Tooling</td><td></td><td>Wider test coverage, better reporting and more reliable execution.</td></tr><tr><td>25 Mar 2026</td><td><a href="api-test-commons-releases/v1.5.0.md">API Test Commons v1.5.0</a></td><td></td><td>Tooling</td><td></td><td>Test data generation, authentication utilities and security handling.</td></tr><tr><td>24 Mar 2026</td><td><a href="0.2.0-infra.md">Infra (Rapid Deployment) 0.2.0</a></td><td><mark style="background-color:blue;">Minor</mark></td><td>Tooling</td><td>infra v0.3.1</td><td>Adds eSignet 1.4.2 integration to the rapid deployment model.</td></tr><tr><td>4 Feb 2026</td><td><a href="partner-management-system-revamp-1.3.0-beta.4/">Partner Management System Revamp 1.3.0-beta.4</a></td><td><mark style="background-color:orange;">Beta</mark></td><td>Separate module</td><td></td><td>ABIS partner type, simpler admin onboarding, OIDC client options and notifications.</td></tr><tr><td>22 Jan 2026</td><td><a href="0.1.0-infra.md">Infra (Rapid Deployment) 0.1.0</a></td><td></td><td>Tooling</td><td>infra v0.3.1</td><td>Stability and configuration fixes, expanded deployment documentation.</td></tr><tr><td>22 Jan 2026</td><td><a href="api-test-commons-releases/v1.3.6.md">API Test Commons v1.3.6</a></td><td><mark style="background-color:green;">Patch</mark></td><td>Tooling</td><td></td><td>Fixes a configuration issue found after v1.3.5.</td></tr></tbody></table>
{% endtab %}
{% endtabs %}

***

{% hint style="info" icon="layer-group" %}
#### MOSIP Platform 1.2.0.4

**27 Oct 2025** · Platform release · Patch · <mark style="background-color:purple;">LTS</mark>

Aligns MOSIP components with the new infrastructure repository for the rapid deployment model.

[View platform release →](1.2.0.4.md)
{% endhint %}

{% tabs %}
{% tab title="Prerelease" icon="flask" %}
N/A
{% endtab %}

{% tab title="Included in This Release" icon="cubes" %}
Refer to the [1.2.0.4 release notes](1.2.0.4.md) for details, including the [repositories released](1.2.0.4.md#repository-released).

<details>

<summary><strong>Repositories shipped with 1.2.0.4 (5)</strong></summary>

| Repository        | Version                                                             |
| ----------------- | ------------------------------------------------------------------- |
| keycloak          | [1.2.0.2](https://github.com/mosip/keycloak/tree/v1.2.0.2)          |
| k8s-infra         | [1.2.1.0](https://github.com/mosip/k8s-infra/tree/v1.2.1.0)         |
| mosip-file-server | [1.2.0.2](https://github.com/mosip/mosip-file-server/tree/v1.2.0.2) |
| mosip-config      | [1.2.4.3](https://github.com/mosip/mosip-config/tree/v1.2.4.3-beta) |
| mosip-helm        | [1.2.0.3](https://github.com/mosip/mosip-helm/tree/v1.2.0.3)        |

</details>
{% endtab %}

{% tab title="Updates After This Release (1)" icon="puzzle-piece-simple" %}
**Released separately after 1.2.0.4 and before v1.2.1.0 (1 release) · 27 Oct 2025 – 25 Dec 2025**

<table><thead><tr><th width="96.1640625">Date</th><th width="128">Release</th><th width="83.74609375">Type</th><th width="100.69140625">Kind</th><th width="110.43359375">Next platform release (v1.2.1.0) ships</th><th>Description</th></tr></thead><tbody><tr><td>17 Nov 2025</td><td><a href="1.2.2.4-id-repository-and-1.2.1.2-id-authentication/">ID Repository &#x26; ID Authentication 1.2.2.4 &#x26; 1.2.1.2</a></td><td><mark style="background-color:green;">Patch</mark></td><td>Platform module</td><td></td><td>Critical bug fixes, automation reliability and infra compatibility.</td></tr></tbody></table>
{% endtab %}

{% tab title="Others (6)" icon="screwdriver-wrench" %}
**Released separately after 1.2.0.4 and before v1.2.1.0 (6 releases) · 27 Oct 2025 – 25 Dec 2025**

<table><thead><tr><th width="83.2265625">Date</th><th>Release</th><th width="80.9765625">Type</th><th width="100.6484375">Kind</th><th width="110.78125">Next platform release (v1.2.1.0) ships</th><th>Description</th></tr></thead><tbody><tr><td>24 Dec 2025</td><td><a href="v1.3.0-dsl.md">DSL Orchestrator &#x26; Packet Creator v1.3.0</a></td><td><mark style="background-color:blue;">Minor</mark></td><td>Tooling</td><td></td><td>Java 21 compatibility with stability, performance and scalability gains.</td></tr><tr><td>1 Dec 2025</td><td><a href="android-registration-client-v1.0.0/">Android Registration Client v1.0.0</a></td><td></td><td>Separate module</td><td></td><td>GA release with GPS tracking and applicant biometric correction.</td></tr><tr><td>28 Nov 2025</td><td><a href="api-test-commons-releases/v1.3.5.md">API Test Commons v1.3.5</a></td><td></td><td>Tooling</td><td></td><td>Feature and stability update to the functional test framework.</td></tr><tr><td>27 Nov 2025</td><td><a href="partner-management-system-1.2.2.3/">Partner Management System 1.2.2.3</a></td><td><mark style="background-color:green;">Patch</mark></td><td>Separate module</td><td></td><td>Fixes critical functional bugs and automation issues.</td></tr><tr><td>13 Nov 2025</td><td><a href="partner-management-system-revamp-1.3.0-beta.3/">Partner Management System Revamp 1.3.0-beta.3</a></td><td><mark style="background-color:orange;">Beta</mark></td><td>Separate module</td><td></td><td>End-to-end support for MISP partners.</td></tr><tr><td>27 Oct 2025</td><td><a href="0.1.0-beta-mosip-rapid-deployment-infrastructure.md">Infra (Rapid Deployment) 0.1.0-beta.1</a></td><td><mark style="background-color:orange;">Beta</mark></td><td>Tooling</td><td></td><td>First beta of the rapid deployment infrastructure.</td></tr></tbody></table>
{% endtab %}
{% endtabs %}

***

{% hint style="info" icon="layer-group" %}
#### MOSIP Platform 1.2.0.3

**5 Sep 2025** · Platform release · Patch · <mark style="background-color:purple;">LTS</mark>

Patch update that improves platform performance and resolves critical bugs.

[View platform release →](1.2.0.3.md)
{% endhint %}

{% tabs %}
{% tab title="Prerelease" icon="flask" %}
N/A
{% endtab %}

{% tab title="Included in This Release" icon="cubes" %}
Refer to the [1.2.0.3 release notes](1.2.0.3.md) for details, including the [repositories released](1.2.0.3.md#repository-released).

<details>

<summary><strong>Repositories shipped with 1.2.0.3 (12)</strong></summary>

| Repository           | Version                                                                            |
| -------------------- | ---------------------------------------------------------------------------------- |
| mosip-config         | [v1.2.4.2](https://github.com/mosip/mosip-config/tree/v1.2.4.2)                    |
| commons              | [v1.2.0.2](https://github.com/mosip/commons/tree/v1.2.0.2)                         |
| mosip-openid-bridge  | [v1.2.0.2](https://github.com/mosip/mosip-openid-bridge/tree/v1.2.0.2)             |
| bio-utils            | [v1.2.0.4](https://github.com/mosip/bio-utils/tree/v1.2.0.4)                       |
| khazana              | [v1.2.0.2](https://github.com/mosip/khazana/tree/v1.2.0.2)                         |
| biosdk-client        | [v1.2.0.2](https://github.com/mosip/biosdk-client/tree/v1.2.0.2)                   |
| artifactory-ref-impl | [v1.2.0.4](https://github.com/mosip/artifactory-ref-impl/tree/v1.2.0.4)            |
| registration         | [v1.2.1.2](https://github.com/mosip/registration/tree/v1.2.1.2)                    |
| durian               | [v1.2.0.2](https://github.com/mosip/durian/tree/v1.2.0.2)                          |
| id-authentication    | [v1.2.1.2-beta.1](https://github.com/mosip/id-authentication/tree/v1.2.1.2-beta.1) |
| id-repository        | [v1.2.2.3](https://github.com/mosip/id-repository/tree/v1.2.2.3)                   |
| packet-manager       | [v1.2.0.4](https://github.com/mosip/packet-manager/tree/v1.2.0.4)                  |

</details>
{% endtab %}

{% tab title="Updates After This Release (2)" icon="puzzle-piece-simple" %}
**Released separately after 1.2.0.3 and before 1.2.0.4 (2 releases) · 5 Sep 2025 – 26 Oct 2025**

<table><thead><tr><th width="92.8203125">Date</th><th width="112.85546875">Release</th><th width="97.015625">Type</th><th width="98.77734375">Kind</th><th width="98.15625">Next platform release (1.2.0.4) ships</th><th>Description</th></tr></thead><tbody><tr><td>5 Sep 2025</td><td><a href="1.2.1.3-admin-services.md">Admin Services 1.2.1.3</a></td><td><mark style="background-color:green;">Patch</mark></td><td>Platform module</td><td></td><td>Fixes to the Admin Services automation test suites.</td></tr><tr><td>5 Sep 2025</td><td><a href="1.2.0.3-pre-registration.md">Pre Registration 1.2.0.3</a></td><td><mark style="background-color:green;">Patch</mark></td><td>Platform module</td><td></td><td>Fixes to the Pre-Registration automation test suites.</td></tr></tbody></table>
{% endtab %}

{% tab title="Others (2)" icon="screwdriver-wrench" %}
**Released separately after 1.2.0.3 and before 1.2.0.4 (2 releases) · 5 Sep 2025 – 26 Oct 2025**

| Date        | Release                                                        | Type                                               | Kind    | Next platform release (1.2.0.4) ships | Description                                            |
| ----------- | -------------------------------------------------------------- | -------------------------------------------------- | ------- | ------------------------------------- | ------------------------------------------------------ |
| 22 Sep 2025 | [API Test Commons v1.3.4](api-test-commons-releases/v1.3.4.md) | <mark style="background-color:green;">Patch</mark> | Tooling |                                       | Helm chart enhancements.                               |
| 5 Sep 2025  | [DSL Orchestrator & Packet Creator v1.2.1.0](dsl-v1.2.1.0.md)  | <mark style="background-color:blue;">Minor</mark>  | Tooling |                                       | Biometric variation generation and new test scenarios. |
{% endtab %}
{% endtabs %}

***

{% hint style="info" icon="layer-group" %}
#### MOSIP Platform 1.2.0.2 <a href="#older-releases" id="older-releases"></a>

**5 Apr 2024** · Platform release · <mark style="background-color:purple;">LTS</mark>

Fixes critical reported bugs to improve stability and usability.

[View platform release →](1.2.0.2/)
{% endhint %}

{% tabs %}
{% tab title="Prerelease" icon="flask" %}
N/A
{% endtab %}

{% tab title="Included in This Release" icon="cubes" %}
Refer to the [1.2.0.2 release notes](1.2.0.2/) for details, including the [repositories released](1.2.0.2/#repository-released).

<details>

<summary><strong>Repositories shipped with 1.2.0.2 (7)</strong></summary>

| Repository                | Version                                                                      |
| ------------------------- | ---------------------------------------------------------------------------- |
| registration-client       | [v1.2.0.2](https://github.com/mosip/registration-client/tree/v1.2.0.2)       |
| mosip-mock-services       | [v1.2.0.2](https://github.com/mosip/mosip-mock-services/tree/v1.2.0.2)       |
| artifactory-ref-impl      | [v1.2.0.2](https://github.com/mosip/artifactory-ref-impl/tree/v1.2.0.2)      |
| mosip-infra               | [v1.2.0.2](https://github.com/mosip/mosip-infra/tree/v1.2.0.2)               |
| mosip-helm                | [v1.2.0.2](https://github.com/mosip/mosip-helm/tree/v1.2.0.2)                |
| k8s-infra                 | [v1.2.0.2](https://github.com/mosip/k8s-infra/tree/v1.2.0.2)                 |
| partner-management-portal | [v1.2.0.2](https://github.com/mosip/partner-management-portal/tree/v1.2.0.2) |

</details>
{% endtab %}

{% tab title="Updates After This Release (10)" icon="puzzle-piece-simple" %}
**Released separately after 1.2.0.2 and before 1.2.0.3 (10 releases) · 5 Apr 2024 – 4 Sep 2025**

<table><thead><tr><th width="93.390625">Date</th><th width="123.96875">Release</th><th width="91.23046875">Type</th><th width="102.67578125">Kind</th><th width="128.6875">Next platform release (1.2.0.3) ships</th><th>Description</th></tr></thead><tbody><tr><td>7 Jul 2025</td><td><a href="1.2.2.2-id-repository.md">ID Repository 1.2.2.2</a></td><td><mark style="background-color:green;">Patch</mark></td><td>Platform module</td><td>id-repository v1.2.2.3</td><td>Fixes to the ID Repository automation test suites.</td></tr><tr><td>7 Jul 2025</td><td><a href="1.2.1.1-beta-id-authentication.md">ID Authentication 1.2.1.1-beta</a></td><td><mark style="background-color:green;">Patch</mark></td><td>Platform module</td><td>id-authentication v1.2.1.2-beta.1</td><td>Fixes to the ID Authentication automation test suites.</td></tr><tr><td>7 Jul 2025</td><td><a href="1.2.0.2-pre-registration.md">Pre Registration 1.2.0.2</a></td><td><mark style="background-color:green;">Patch</mark></td><td>Platform module</td><td></td><td>Fixes to the Pre-Registration automation test suites.</td></tr><tr><td>7 Jul 2025</td><td><a href="1.2.1.2-resident-services.md">Resident Services 1.2.1.2</a></td><td><mark style="background-color:green;">Patch</mark></td><td>Platform module</td><td></td><td>Fixes to the Resident Services automation test suites.</td></tr><tr><td>7 Jul 2025</td><td><a href="1.2.1.2-admin-services.md">Admin Services 1.2.1.2</a></td><td><mark style="background-color:green;">Patch</mark></td><td>Platform module</td><td></td><td>Fixes to the Admin Services automation test suites.</td></tr><tr><td>27 May 2025</td><td><a href="registration-v1.2.1.1.md">Registration v1.2.1.1</a></td><td><mark style="background-color:green;">Patch</mark></td><td>Platform module</td><td>registration v1.2.1.2</td><td>Critical fixes for Credential Requestor, Registration Processor and Notification.</td></tr><tr><td>16 Apr 2025</td><td><a href="v1.2.1.0-registration-processor/">Registration Processor v1.2.1.0</a></td><td></td><td>Platform module</td><td>registration v1.2.1.2</td><td>Supports packet creation from external sources for easier integration.</td></tr><tr><td>8 Jan 2025</td><td><a href="1.2.0.2-reg-processor-and-id-repo/">Registration Processor &#x26; ID Repository 1.2.0.2</a></td><td></td><td>Platform module</td><td>registration v1.2.1.2, id-repository v1.2.2.3</td><td>Custom Handle support during new registration with the Android Registration Client.</td></tr><tr><td>26 Aug 2024</td><td><a href="1.2.2.0-mosip-config.md">MOSIP Config 1.2.2.0</a></td><td></td><td>Platform module</td><td>mosip-config v1.2.4.2</td><td>Routes biometric data updates correctly to manual adjudication.</td></tr><tr><td>3 May 2024</td><td><a href="1.2.1.0/">ID Authentication 1.2.1.0</a></td><td></td><td>Platform module</td><td>id-authentication v1.2.1.2-beta.1</td><td>Resolves UIN and VID related errors during authentication.</td></tr></tbody></table>
{% endtab %}

{% tab title="Others (17)" icon="screwdriver-wrench" %}
**Released separately after 1.2.0.2 and before 1.2.0.3 (17 releases) · 5 Apr 2024 – 4 Sep 2025**

<table><thead><tr><th width="96.82421875">Date</th><th>Release</th><th width="93.10546875">Type</th><th width="100.99609375">Kind</th><th width="105.359375">Next platform release (1.2.0.3) ships</th><th>Description</th></tr></thead><tbody><tr><td>29 Aug 2025</td><td><a href="partner-management-system-revamp-1.3.0-beta.2/">Partner Management System Revamp 1.3.0-beta.2</a></td><td><mark style="background-color:orange;">Beta</mark></td><td>Separate module</td><td></td><td>Java 21 upgrade; FTM chip certificate, SBI and API key notifications.</td></tr><tr><td>8 Aug 2025</td><td><a href="android-registration-client-0.12.0/">Android Registration Client v0.12.0</a></td><td><mark style="background-color:orange;">Beta</mark></td><td>Separate module</td><td></td><td>Forgot password, AID QR code scan and Lost UIN.</td></tr><tr><td>24 Jul 2025</td><td><a href="pms-revamp-1.3.0-beta.1.md">Partner Management System Revamp 1.3.0-beta.1</a></td><td><mark style="background-color:orange;">Beta</mark></td><td>Separate module</td><td></td><td>Java 21 upgrade and certificate expiry notifications.</td></tr><tr><td>5 Jul 2025</td><td><a href="pms-revamp-v1.2.2.2.md">Partner Management System Revamp 1.2.2.2</a></td><td><mark style="background-color:green;">Patch</mark></td><td>Separate module</td><td></td><td>Fixes backward compatibility with earlier MOSIP platform versions.</td></tr><tr><td>1 Jul 2025</td><td><a href="api-test-commons-releases/v1.3.3.md">API Test Commons v1.3.3</a></td><td><mark style="background-color:green;">Patch</mark></td><td>Tooling</td><td></td><td>Watchdog-based execution control, richer reporting and Slack notifications.</td></tr><tr><td>21 May 2025</td><td><a href="pms-revamp-release-1.2.2.1-patch/">Partner Management System Revamp 1.2.2.1</a></td><td><mark style="background-color:green;">Patch</mark></td><td>Separate module</td><td></td><td>Makes PMS Revamp backward compatible with earlier MOSIP platform versions.</td></tr><tr><td>9 Apr 2025</td><td><a href="android-registration-client-v0.11.0/">Android Registration Client v0.11.0</a></td><td></td><td>Separate module</td><td></td><td>Handles during new registration, operator onboarding updates and dashboard.</td></tr><tr><td>27 Mar 2025</td><td><a href="api-test-commons-releases/v1.3.2.md">API Test Commons v1.3.2</a></td><td></td><td>Tooling</td><td></td><td>YAML loading improvements, security fixes and bug resolutions.</td></tr><tr><td>10 Mar 2025</td><td><a href="partner-management-system-1.2.2.0/">Partner Management System 1.2.2.0</a></td><td></td><td>Separate module</td><td></td><td>New Partner Management System UI with all legacy features.</td></tr><tr><td>28 Jan 2025</td><td><a href="resident-services-v0.9.1/">Resident Services v0.9.1</a></td><td><mark style="background-color:green;">Patch</mark></td><td>Separate module</td><td></td><td>Bug fixes, security and performance improvements after v0.9.0.</td></tr><tr><td>28 Jan 2025</td><td><a href="api-test-commons-releases/v1.3.1.md">API Test Commons v1.3.1</a></td><td></td><td>Tooling</td><td></td><td>Enhancements and bug fixes to the functional tests.</td></tr><tr><td>12 Dec 2024</td><td><a href="api-test-commons-releases/v1.3.0.md">API Test Commons v1.3.0</a></td><td></td><td>Tooling</td><td></td><td>New features and enhancements to the functional tests.</td></tr><tr><td>10 Sep 2024</td><td><a href="android-registration-client-0.11.0-beta.1/">Android Registration Client 0.11.0-beta.1</a></td><td><mark style="background-color:orange;">Beta</mark></td><td>Separate module</td><td></td><td>Supervisor's approval and manual application upload or export.</td></tr><tr><td>3 Sep 2024</td><td><a href="partner-management-system-1.3.0-dp1/">Partner Management System 1.3.0-dp.1</a></td><td><mark style="background-color:orange;">Developer Preview</mark></td><td>Separate module</td><td></td><td>First step of the PMS revamp: the new Partner Management Portal.</td></tr><tr><td>5 Aug 2024</td><td><a href="api-test-commons-releases-1.md">API Test Commons v1.2.1</a></td><td></td><td>Tooling</td><td></td><td>New features and enhancements to the functional tests.</td></tr><tr><td>14 Jun 2024</td><td><a href="android-registration-client-v0.10.0/">Android Registration Client v0.10.0</a></td><td><mark style="background-color:orange;">Beta</mark></td><td>Separate module</td><td></td><td>Operator onboarding and dashboard.</td></tr><tr><td>30 May 2024</td><td><a href="resident-services-0.9.0/">Resident Services 0.9.0</a></td><td></td><td>Separate module</td><td></td><td>Resident self-services; runs on MOSIP platform 1.2.0.1.</td></tr></tbody></table>
{% endtab %}
{% endtabs %}

***

{% hint style="info" icon="layer-group" %}
#### MOSIP Platform 1.2.0.1

**19 Mar 2024** · Platform release · <mark style="background-color:purple;">LTS</mark>

Brings together everything released in beta, including the upgrade to V3 architecture, DSL automation scripts and the Credential Requestor Stage.

[View platform release →](release-notes-1.2.0.1/)
{% endhint %}

{% tabs %}
{% tab title="Prerelease" icon="flask" %}
* [Beta 4](release-notes-1.2.0.1-b4/) (12 Jan 2024)
* [Beta 3](release-notes-1.2.0.1-b3/) (14 Apr 2023)
* [Beta 2](release-notes-1.2.0.1-b2.md) (8 Jan 2023)
* [Beta 1](release-notes-1.2.0.1-beta/) (14 Oct 2022)
{% endtab %}

{% tab title="Included in This Release" icon="cubes" %}
Refer to the [1.2.0.1 release notes](release-notes-1.2.0.1/) for details, including the [repositories released](release-notes-1.2.0.1/#repository-released).

<details>

<summary><strong>Repositories shipped with 1.2.0.1 (44)</strong></summary>

| Repository                  | Version                                                                        |
| --------------------------- | ------------------------------------------------------------------------------ |
| admin-ui                    | [v1.2.0.1](https://github.com/mosip/admin-ui/tree/v1.2.0.1)                    |
| artifactory-ref-impl        | [v1.2.0.1](https://github.com/mosip/artifactory-ref-impl/tree/v1.2.0.1)        |
| admin-services              | [v1.2.0.1](https://github.com/mosip/admin-services/tree/v1.2.0.1)              |
| audit-manager               | [v1.2.0.1](https://github.com/mosip/audit-manager/tree/v1.2.0.1)               |
| biosdk-client               | [v1.2.0.1](https://github.com/mosip/biosdk-client/tree/v1.2.0.1)               |
| commons                     | [v1.2.0.1](https://github.com/mosip/commons/tree/v1.2.0.1)                     |
| id-authentication           | [v1.2.0.1](https://github.com/mosip/id-authentication/tree/v1.2.0.1)           |
| id-repository               | [v1.2.0.1](https://github.com/mosip/id-repository/tree/v1.2.0.1)               |
| otp-manager                 | [v1.2.0.1](https://github.com/mosip/otp-manager/tree/v1.2.0.1)                 |
| packet-manager              | [v1.2.0.1](https://github.com/mosip/packet-manager/tree/v1.2.0.1)              |
| demosdk                     | [v1.2.0.1](https://github.com/mosip/demosdk/tree/v1.2.0.1)                     |
| durian                      | [v1.2.0.1](https://github.com/mosip/durian/tree/v1.2.0.1)                      |
| keymanager                  | [v1.2.0.1](https://github.com/mosip/keymanager/tree/v1.2.0.1)                  |
| postgres-init               | [v1.2.0.1](https://github.com/mosip/postgres-init/tree/v1.2.0.1)               |
| partner-management-services | [v1.2.0.1](https://github.com/mosip/partner-management-services/tree/v1.2.0.1) |
| pre-registration            | [v1.2.0.1](https://github.com/mosip/pre-registration/tree/v1.2.0.1)            |
| print                       | [v1.2.0.1](https://github.com/mosip/print/tree/v1.2.0.1)                       |
| resident-services           | [v1.2.0.1](https://github.com/mosip/resident-services/tree/v1.2.0.1)           |
| registration                | [v1.2.0.1](https://github.com/mosip/registration/tree/v1.2.0.1)                |
| registration-client         | [v1.2.0.1](https://github.com/mosip/registration-client/tree/v1.2.0.1)         |
| mosip-openid-bridge         | [v1.2.0.1](https://github.com/mosip/mosip-openid-bridge/tree/v1.2.0.1)         |
| mosip-functional-tests      | [v1.2.0.1](https://github.com/mosip/mosip-functional-tests/tree/v1.2.0.1)      |
| biosdk-services             | [v1.2.0.1](https://github.com/mosip/biosdk-services/tree/v1.2.0.1)             |
| bio-utils                   | [v1.2.0.2](https://github.com/mosip/bio-utils/tree/v1.2.0.2)                   |
| mosip-config                | [v1.2.0.1](https://github.com/mosip/mosip-config/tree/v1.2.0.1)                |
| mosip-helm                  | [v1.2.0.1](https://github.com/mosip/mosip-helm/tree/v1.2.0.1)                  |
| keycloak                    | [v1.2.0.1](https://github.com/mosip/keycloak/tree/v1.2.0.1)                    |
| khazana                     | [v1.2.0.1](https://github.com/mosip/khazana/tree/v1.2.0.1)                     |
| mosip-automation-tests      | [v1.2.0.1](https://github.com/mosip/mosip-automation-tests/tree/v1.2.0.1)      |
| mosip-onboarding            | [v1.2.0.1](https://github.com/mosip/mosip-onboarding/tree/v1.2.0.1)            |
| mosip-data                  | [v1.2.0.1](https://github.com/mosip/mosip-data/tree/v1.2.0.1)                  |
| mosip-infra                 | [v1.2.0.1](https://github.com/mosip/mosip-infra/tree/v1.2.0.1)                 |
| mosip-ref-impl              | [v1.2.0.1](https://github.com/mosip/mosip-ref-impl/tree/v1.2.0.1)              |
| mosip-file-server           | [v1.2.0.1](https://github.com/mosip/mosip-file-server/tree/v1.2.0.1)           |
| mosip-mock-services         | [v1.2.0.1](https://github.com/mosip/mosip-mock-services/tree/v1.2.0.1)         |
| mock-smtp-sms               | [v1.0.0](https://github.com/mosip/mock-smtp-sms/tree/v1.0.0)                   |
| migration-utility           | [1.0.0](https://github.com/mosip/migration-utility/tree/v1.0.0)                |
| k8s-infra                   | [v1.2.0.1](https://github.com/mosip/k8s-infra/tree/v1.2.0.1)                   |
| reporting                   | [v1.2.0.1](https://github.com/mosip/reporting/tree/v1.2.0.1)                   |
| pre-registration-ui         | [v1.2.0.1](https://github.com/mosip/pre-registration-ui/tree/v1.2.0.1)         |
| digital-card-service        | [v1.2.0.1](https://github.com/mosip/digital-card-service/tree/v1.2.0.1)        |
| tusd-server                 | [v1.2.0.1](https://github.com/mosip/tusd-server/tree/v1.2.0.1)                 |
| converters                  | [v1.2.0.1](https://github.com/mosip/converters/tree/v1.2.0.1)                  |
| websub                      | [v1.2.0.1](https://github.com/mosip/websub/tree/v1.2.0.1)                      |

</details>
{% endtab %}

{% tab title="Updates After This Release (0)" icon="puzzle-piece-simple" %}
No platform module releases recorded for this period (19 Mar 2024 – 4 Apr 2024).
{% endtab %}

{% tab title="Others (0)" icon="screwdriver-wrench" %}
No product or tooling releases recorded for this period (19 Mar 2024 – 4 Apr 2024).
{% endtab %}
{% endtabs %}

***

{% hint style="info" icon="layer-group" %}
#### MOSIP Platform 1.2.0

**14 Feb 2022** · Platform release · Asymmetric Amoeba · <mark style="background-color:purple;">LTS</mark>

The Long Term Support release: manageability, usability, performance, security and support for multiple languages.

[View platform release →](release-notes/)
{% endhint %}

{% tabs %}
{% tab title="Prerelease" icon="flask" %}
N/A
{% endtab %}

{% tab title="Included in This Release" icon="cubes" %}
Refer to the [1.2.0 release notes](release-notes/) for details, including the repositories released.

<details>

<summary><strong>Repositories shipped with 1.2.0 (35)</strong></summary>

| Repository                  | Version                                                                    |
| --------------------------- | -------------------------------------------------------------------------- |
| pre-registration-ui         | [v1.2.0](https://github.com/mosip/pre-registration-ui/tree/v1.2.0)         |
| pre-registration            | [v1.2.0](https://github.com/mosip/pre-registration/tree/v1.2.0)            |
| registration-client         | [v1.2.0](https://github.com/mosip/registration-client/tree/v1.2.0)         |
| registration                | [v1.2.0](https://github.com/mosip/registration/tree/v1.2.0)                |
| id-repository               | [v1.2.0](https://github.com/mosip/id-repository/tree/v1.2.0)               |
| id-authentication           | [v1.2.0](https://github.com/mosip/id-authentication/tree/v1.2.0)           |
| biosdk-client               | [v1.2.0](https://github.com/mosip/biosdk-client/tree/v1.2.0)               |
| biosdk-services             | [v1.2.0](https://github.com/mosip/biosdk-services/tree/v1.2.0)             |
| demosdk                     | [v1.2.0](https://github.com/mosip/demosdk/tree/v1.2.0)                     |
| admin-ui                    | [v1.2.0](https://github.com/mosip/admin-ui/tree/v1.2.0)                    |
| admin-services              | [v1.2.0](https://github.com/mosip/admin-services/tree/v1.2.0)              |
| resident-services           | [v1.2.0](https://github.com/mosip/resident-services/tree/v1.2.0)           |
| commons                     | [v1.2.0](https://github.com/mosip/commons/tree/v1.2.0)                     |
| packet-manager              | [v1.2.0](https://github.com/mosip/packet-manager/tree/v1.2.0)              |
| keymanager                  | [v1.2.0](https://github.com/mosip/keymanager/tree/v1.2.0)                  |
| audit-manager               | [v1.2.0](https://github.com/mosip/audit-manager/tree/v1.2.0)               |
| durian                      | [v1.2.0](https://github.com/mosip/durian/tree/v1.2.0)                      |
| websub                      | [v1.2.0](https://github.com/mosip/websub/tree/v1.2.0)                      |
| keycloak                    | [v1.2.0](https://github.com/mosip/keycloak/tree/v1.2.0)                    |
| bio-utils                   | [v1.2.0](https://github.com/mosip/bio-utils/tree/v1.2.0)                   |
| khazana                     | [v1.2.0](https://github.com/mosip/khazana/tree/v1.2.0)                     |
| mosip-openid-bridge         | [v1.2.0](https://github.com/mosip/mosip-openid-bridge/tree/v1.2.0)         |
| Partner-management-portal   | [v1.2.0](https://github.com/mosip/Partner-management-portal/tree/v1.2.0)   |
| partner-management-services | [v1.2.0](https://github.com/mosip/partner-management-services/tree/v1.2.0) |
| reporting                   | [v1.2.0](https://github.com/mosip/reporting/tree/v1.2.0)                   |
| print                       | [v1.2.0](https://github.com/mosip/print/tree/v1.2.0)                       |
| mosip-ref-impl              | [v1.2.0](https://github.com/mosip/mosip-ref-impl/tree/v1.2.0)              |
| artifactory-ref-impl        | [v1.2.0](https://github.com/mosip/artifactory-ref-impl/tree/v1.2.0)        |
| authentication-demo-ui      | [v1.2.0](https://github.com/mosip/authentication-demo-ui/tree/v1.2.0)      |
| mosip-config                | [v1.2.0](https://github.com/mosip/mosip-config/tree/v1.2.0)                |
| mosip-data                  | [v1.2.0](https://github.com/mosip/mosip-data/tree/v1.2.0)                  |
| mosip-mock-services         | [v1.2.0](https://github.com/mosip/mosip-mock-services/tree/v1.2.0)         |
| mosip-infra                 | [v1.2.0-rc1](https://github.com/mosip/mosip-infra/tree/v1.2.0-rc1)         |
| mosip-automation-tests      | [v1.2.0](https://github.com/mosip/mosip-automation-tests/tree/v1.2.0)      |
| mosip-functional-tests      | [v1.2.0](https://github.com/mosip/mosip-functional-tests/tree/v1.2.0)      |

</details>
{% endtab %}

{% tab title="Updates After This Release (0)" icon="puzzle-piece-simple" %}
**Released separately after 1.2.0 and before 1.2.0.1 (0 releases) · 14 Feb 2022 – 18 Mar 2024**

No platform module releases recorded for this period.
{% endtab %}

{% tab title="Others (3)" icon="screwdriver-wrench" %}
**Released separately after 1.2.0 and before 1.2.0.1 (3 releases) · 14 Feb 2022 – 18 Mar 2024**

<table><thead><tr><th width="116.5234375">Date</th><th>Release</th><th width="106.4296875">Type</th><th width="111.77734375">Kind</th><th width="103.65625">Next platform release (1.2.0.1) ships</th><th>Description</th></tr></thead><tbody><tr><td>26 Feb 2024</td><td><a href="release-notes-android-reg-client-0.9.0/">Android Registration Client 0.9.0</a></td><td><mark style="background-color:orange;">Beta</mark></td><td>Separate module</td><td></td><td>Device trust validation and transliteration.</td></tr><tr><td>7 Nov 2023</td><td><a href="release-notes-android-reg-client-dp1.md">Android Registration Client DP1</a></td><td><mark style="background-color:orange;">Developer Preview</mark></td><td>Separate module</td><td></td><td>First developer preview of the tablet registration client.</td></tr><tr><td>12 Sep 2023</td><td><a href="release-notes-resident-portal-dp1.md">Resident Services DP1</a></td><td><mark style="background-color:orange;">Developer Preview</mark></td><td>Separate module</td><td></td><td>Developer preview; runs on MOSIP platform 1.2.0.1-B3.</td></tr></tbody></table>
{% endtab %}
{% endtabs %}

***
