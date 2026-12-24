# Roadmap 2027 & Beyond

Here we present the product roadmap for **MOSIP** Identity for the calendar year 2027 and our strategic horizon forward.

This roadmap outlines the planned features, progress, and release details for 'MOSIP Identity and Modules'.

> Annual product cycle of **MOSIP** commences in **January** and concludes in **December**.

For detailed and module-wise roadmaps, please refer to the respective sections; [MOSIP Identity](roadmap-2027-and-beyond.md#mosip-identity), [Resident Portal](roadmap-2027-and-beyond.md#resident-portal), [CTK](roadmap-2027-and-beyond.md#compliance-toolkit-ctk), [Integrations](roadmap-2027-and-beyond.md#integrations) and [Security & DevOps](roadmap-2027-and-beyond.md#security-and-devops).

{% hint style="info" %}
**Note:** This roadmap reflects our current plans and priorities. It does not constitute a commitment to deliver specific features or timelines. We may adjust priorities, scope, or sequencing to address country-specific requirements, evolving security needs, and other operational considerations.
{% endhint %}

<details>

<summary><strong>Vision</strong></summary>

Give every country a quantum-ready, secure and vendor-neutral identity platform that enrols people with high assurance, issues verifiable, consented credentials, interoperates through open standards and runs reliably at scale, so that every resident, including the hardest to reach, can manage their identity themselves.

</details>

### MOSIP Identity

{% hint style="success" icon="lightbulb-exclamation-on" %}
**Important**: Automation and security enhancements will be undertaken across all MOSIP modules, covering both platform-wide and component-specific needs.
{% endhint %}

<table>
  <thead>
    <tr>
      <th>Priority</th>
      <th>Module</th>
      <th>Feature</th>
      <th>Status</th>
      <th>Release</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>P1</td><td>Platform</td><td><p><strong>Support for Claim 169</strong></p><ul><li>Enabling platform to issue claim 169 compliant QR code as part of ID issuance</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P1</td><td>Platform</td><td><p><strong>Enable the platform to support VC</strong></p><ul><li>Enable operator to use VC during login/authentication/onboarding</li><li>Enable residents to share document as VC to submit as evidence</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P1</td><td>Platform</td><td><p><strong>Real time ID issuance</strong></p><ul><li>Issuing ID and ID as VC</li><li>Priority packet processing for VIPs to issue ID immediately</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P1</td><td>Platform</td><td><p><strong>Consent Management - Platform-level consent framework</strong></p><ul><li>Enables residents to understand, approve, track and potentially withdraw consent when their identity information is shared with a service provider</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P1</td><td>Platform</td><td><p><strong>Upgrade to Java 25</strong></p><ul><li>Upgrade to JAVA 25 tech to support quantum cryptography</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P1</td><td>Platform</td><td><p><strong>Support for quantum cryptography</strong></p><ul><li>Introducing capabilities for quantum-safe cryptographic algorithms ensures future-proofing of identity systems against quantum computing threats</li><li>Enhancing long-term security and resilience of digital identities</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P1</td><td>Registration Client</td><td><p><strong>Liveness detection during registration &amp; authentication</strong></p><ol><li>Enabling reg client &amp; ARC to support liveness check while capturing the face image</li><li>Enabling IDA for liveness check during authentication</li></ol></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P1</td><td>Key Manager</td><td><p><strong>PKI integration with MOSIP</strong></p><ul><li>When a country has its own keymanager, how that can be reused for integration of MOSIP</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P1</td><td>Platform</td><td><p><strong>Improving MOSIP for brownfield</strong></p><ul><li>Creating a tool which supports brownfield migration</li><li>Schema mapping framework</li><li>Identity merge</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P1</td><td>Reg Client / Resident Portal</td><td><p><strong>Deceased Resident Handling</strong></p><ul><li>Deceased Resident Handling - end-to-end</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P1</td><td>Platform</td><td><p><strong>Support other storage systems</strong></p><ul><li>Researching other storage systems similar to Minio and enabling Platform to support systems such as HDFS</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P1</td><td>Registration &amp; Admin Portal</td><td><p><strong>Revocation/Deactivation/Reactivation of UIN</strong></p><ul><li>As part of country requirement, revoking UIN and making this feature configurable</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P1</td><td>Registration</td><td><p><strong>Enable Manual Verification for Biometric Correction Flow</strong></p><ul><li>Allowing Manual Verifier to review biometrics once before triggering biometric correction flow</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P1</td><td>Registration</td><td><p><strong>Token validation for parent for CRVS</strong></p><ul><li>Validating the user info token sent by CRVS at the packet manager before packet processing starts</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P1</td><td>Platform</td><td><p><strong>OCSP (Online Certificate Status Proto) Support</strong></p><ul><li>Online status check of certificate for certificate revocation, suspension or other status</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P1</td><td>Platform</td><td><p><strong>Enhacement of Custom Handle</strong></p><ul><li>Enabling update UIN using handle</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P1</td><td>Platform</td><td><p><strong>mosip-file server dependency removal</strong></p><ul><li>Remove the pre-stored certificate used for authentication and introduce on-demand certificate issuance</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P2</td><td>Platform</td><td><p><strong>Self registration portal</strong></p><ul><li>Enabling resident to register themselves online instead of visiting centres</li><li>Enable the registration client as web based</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P2</td><td>Pre Reg &amp; Resident</td><td><p><strong>Merging of Pre Reg &amp; Resident</strong></p><ul><li>Reduces the number of services and enhances deployability</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P2</td><td>Resident &amp; Pre Registration</td><td><p><strong>USSD Service enabled</strong></p><ul><li>Support USSD for appointment booking</li><li>Support USSD for resident features</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P2</td><td>Platform</td><td><p><strong>On demand Card printing</strong></p><ul><li>Reusing the existing credential requestor stage with queue architecture</li><li>Reg Client enables on-demand card printing in real time</li><li>UI changes to enter AID and trigger on-demand card printing</li><li>Server-side accommodation to make the process synchronous</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P2</td><td>Platform</td><td><p><strong>AI &amp; Intelligent Identity: Identity data anomaly detection</strong></p><ul><li>Identify unusual changes in demographic, biometric or identity attributes across the identity lifecycle</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P2</td><td>Platform</td><td><p><strong>AI Tool/agent to support configuration during the deployment</strong></p><ul><li>This feature can be placed in the admin portal</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P2</td><td>Pre Registration</td><td><p><strong>Ability to book appointment based on reason, e.g. Lost, Update</strong></p><ul><li>Allowing user to make appointment based on their need</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P2</td><td>Platform</td><td><p><strong>Logging System</strong></p><ul><li>Analysing and enabling proper logging system</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P2</td><td>KeyManager</td><td><p><strong>Key &amp; Certificate Expiry Notification</strong></p><ul><li>Send scheduled notifications to system admin about key expiry and auto renewals</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P2</td><td>Registration Client &amp; ARC</td><td><p><strong>Enhanced Parent/Guardian Authentication for Child Registration</strong></p><ul><li>Enabling realtime authentication of parent/guardian during online child registration</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P2</td><td>Admin Portal</td><td><p><strong>Enhancing Lost AID feature</strong></p><ul><li>Enabling users to identify lost AID in a more user-friendly way</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P2</td><td>Registration</td><td><p><strong>Biometric Adaptive Learning</strong></p><ul><li>Check and notify for child biometric updates based on age</li><li>Store biometric exceptional details in UIN data</li><li>Notify resident/parent when biometric updates expire</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P2</td><td>Platform</td><td><p><strong>DB Agnostic</strong></p><ul><li>Enabling MOSIP to run on a small set of certified relational databases, not just PostgreSQL, from a single build</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P2</td><td>Platform</td><td><p><strong>Update using VID</strong></p><ul><li>Let residents request identity-data updates with their Virtual ID instead of their UIN on every update channel</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P3</td><td>Platform</td><td><p><strong>Supporting tools to avoid vendor lock-in</strong></p><ul><li>ABIS migration</li><li>Performance and re-extraction - Read the raw data from existing ID system and create a gallery in new ABIS</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P3</td><td>Platform</td><td><p><strong>Multi-language support for documents (OCR Feature)</strong></p><ul><li>Translation of current content</li><li>Enabling FE for user to select language</li><li>Enabling documents for auto translation based on selected language</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P3</td><td>Platform</td><td><p><strong>Issuance of ID: Stateless/Homeless/Refugees</strong></p><ul><li>Giving one common solution for all countries to integrate with UNHCR using a messaging bus for data sharing</li><li>Use-case integration to demonstrate this capability in collaboration</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P3</td><td>Platform</td><td><p><strong>Inclusion: Mentally Challenged, Children</strong></p><ul><li>ICAO Validation during registration</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P3</td><td>Platform</td><td><p><strong>Support for multiple ingress for deployment</strong></p><ul><li>Removing dependency from specific Istio ingress models</li><li>Avoiding vendor lock-in</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P3</td><td>Platform</td><td><p><strong>Conveying any update in the existing data to integrated system</strong></p><ul><li>Policy-based update of demographic details</li><li>Enabling MOSIP to send updated details to integrated systems based on policy and user consent</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P3</td><td>Registration Client</td><td><p><strong>Verifying Claims/Attributes during registration</strong></p><ul><li>Verified attributes feature to be implemented from registration</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P3</td><td>Registration</td><td><p><strong>Effectively Reporting &amp; Monitoring</strong></p><ul><li>Enhancing reporting module</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P3</td><td>Pre Registration</td><td><p><strong>Reminder Notification regarding the appointment</strong></p><ul><li>Send reminder notification to residents regarding upcoming appointments</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P3</td><td>RC &amp; ARC</td><td><p><strong>Enable operator to confirm the type of packet they want to create</strong></p><ul><li>Enhancing the UI to confirm which flow the operator wants to proceed with in Reg Client</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P3</td><td>Admin Portal</td><td><p><strong>Packet Reprocessing</strong></p><ul><li>Enabling the admin to reprocess specific or bulk packets through the admin portal</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P3</td><td>Admin Portal</td><td><p><strong>Revamp of Admin Portal</strong></p><ul><li>Redesigning the admin portal</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P3</td><td>Registration Client &amp; ID Authentication</td><td><ul><li>Enable support for contactless fingerprint and contactless palm</li><li>Voice support for registration and authentication</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P3</td><td>Platform</td><td><p><strong>Federated ID</strong></p><ul><li>Acceptance of ID issued in one country in another country: inter-op testing/use cases</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P3</td><td>Platform</td><td><p><strong>MOSIP integration/support openspec</strong></p><ul><li>Supporting openspec for MOSIP</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P3</td><td>IDA</td><td><p><strong>Biometric Discovery and Update Notification</strong></p><ul><li>Use discovery mode after biometric authentication failure to identify the best matching finger</li><li>Notify residents when their biometric record may need updating</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P4</td><td>Platform</td><td><p><strong>Reg. Client: In real-time - verify if an individual's biometrics already exists - ABIS check</strong></p><ul><li>During the registration itself perform deduplication to reduce the MA load</li></ul></td><td>🔵 Planned</td><td></td></tr>
    <tr><td>P4</td><td>Platform</td><td><p><strong>Support for multiple cloud providers</strong></p><ul><li>Support for multiple cloud providers for rapid deployment model</li></ul></td><td>🔵 Planned</td><td></td></tr>
  </tbody>
</table>

### Resident Portal

<table><thead><tr><th width="95.73828125" valign="middle">Priority 🗓️</th><th width="490.96484375" valign="middle">Feature 🛠️</th><th width="125.3515625">Status 📊</th><th width="184.4296875">Release📌</th></tr></thead><tbody><tr><td valign="middle">P1</td><td valign="middle"><p><strong>Notification System Controls</strong></p><p></p><ul><li>Resident to enable or disable notification</li></ul></td><td>🔵 Planned</td><td></td></tr><tr><td valign="middle">P2</td><td valign="middle"><p><strong>Resident Portal to support ID as pre generated VC</strong></p><p></p><ul><li>Allowing resident to download his/her ID as VC through resident portal once UIN is generated</li></ul></td><td>🔵 Planned</td><td></td></tr><tr><td valign="middle">P2</td><td valign="middle"><p><strong>UIN Lifecycle History</strong></p><p></p><ul><li>Resident should be able to view all the updates of his/her UIN irrespective of changes performed through 'Resident-Portal' or 'Registration-Client'</li></ul></td><td>🔵 Planned</td><td></td></tr><tr><td valign="middle">P2</td><td valign="middle"><p><strong>USSD Service enabled</strong></p><p></p><ul><li>Support USSD for appointment booking</li><li>Support USSD for resident features</li></ul></td><td>🔵 Planned</td><td></td></tr><tr><td valign="middle">P3</td><td valign="middle"><p><strong>AI-powered Resident Assistance</strong></p><p></p><ul><li>Provide conversational assistance to residents for registration, updates, credential management and identity related services</li></ul></td><td>🔵 Planned</td><td></td></tr><tr><td valign="middle">P4</td><td valign="middle"><p><strong>Resident portal revamp</strong></p><p></p><ul><li>Resident portal revamp &#x26; mobile responsiveness</li></ul></td><td>🔵 Planned</td><td></td></tr></tbody></table>

### Compliance Toolkit (CTK)

<table><thead><tr><th width="95.73828125" valign="middle">Priority 🗓️</th><th width="490.44921875" valign="middle">Feature 🛠️</th><th width="127.41015625">Status 📊</th><th width="97.953125">Release📌</th></tr></thead><tbody><tr><td valign="middle">P1</td><td valign="middle"><p><strong>CTK: NFIQ 2.0 Support &#x26; Mock SDK to support NFIQ2.0</strong></p><p></p><ul><li>Enable NFIQ 2.0 support in CTK and MockSDK</li></ul></td><td>🔵 Planned</td><td></td></tr></tbody></table>

### Integrations

<table><thead><tr><th width="95.73828125" valign="middle">Priority 🗓️</th><th width="485.92578125" valign="middle">Feature 🛠️</th><th width="126.89453125">Status 📊</th><th width="178.703125">Release📌</th></tr></thead><tbody><tr><td valign="middle">P1</td><td valign="middle"><p><strong>MOSIP to operate as identity system to issue functional ID</strong></p><p></p><ul><li>Platform operates as the identity system behind functional IDs (Biometric-based IDs: Health ID, Tax ID)</li></ul></td><td>🔵 Planned</td><td></td></tr></tbody></table>

### Security and DevOps

<table><thead><tr><th width="95.73828125" valign="middle">Priority 🗓️</th><th width="141.8984375" valign="middle">Module</th><th width="375.953125" valign="middle">Feature 🛠️</th><th width="110.0625">Status 📊</th><th width="97.953125">Release📌</th></tr></thead><tbody><tr><td valign="middle">P1 </td><td valign="middle"><strong>Security</strong></td><td valign="middle"><p><strong>RASP support</strong></p><p></p><ul><li>RASP (Runtime Application Self-Protection) provides real-time protection for applications by detecting and mitigating threats during runtime </li><li>It helps prevent attacks like SQL injection, cross-site scripting, and unauthorised access</li><li>For countries, RASP enhances the security of identity services, ensuring continuous protection against evolving cyber threats</li></ul></td><td>🔵 Planned</td><td></td></tr><tr><td valign="middle">P1</td><td valign="middle"><strong>Security</strong></td><td valign="middle"><p><strong>Adoption of DHI</strong></p><p></p><ul><li>Enabling platform to support DHI (docker hardened images)</li></ul></td><td>🔵 Planned</td><td></td></tr><tr><td valign="middle">P1</td><td valign="middle"><strong>DevOps</strong></td><td valign="middle"><p><strong>Kubernetes upgrade 1.3.x</strong></p><p></p><ul><li>Kubernetes version upgrade to latest one</li></ul></td><td>🔵 Planned</td><td></td></tr><tr><td valign="middle">P1</td><td valign="middle"><strong>DevOps</strong></td><td valign="middle"><p><strong>External Service Upgrade</strong></p><p><br>1. ClamAV<br>2. ActiveMQ<br>3. Kafka<br>etc.</p></td><td>🔵 Planned</td><td></td></tr><tr><td valign="middle">P1</td><td valign="middle"><strong>DevOps</strong></td><td valign="middle"><p><strong>Rapid deployment updates</strong></p><p></p><ul><li>Rapid deployment updates for upgrades of third party items, ingress and kubernetes</li></ul></td><td>🔵 Planned</td><td></td></tr><tr><td valign="middle">P1</td><td valign="middle"><strong>DevOps</strong></td><td valign="middle"><p><strong>Keycloak Upgrade</strong></p><p></p><ul><li>keycloak Upgrade<br></li></ul></td><td>🔵 Planned</td><td></td></tr><tr><td valign="middle">P2</td><td valign="middle"><strong>DevOps</strong></td><td valign="middle"><p><strong>Circuit breaker</strong></p><p></p><ul><li>Circuit breaker addition to MOSIP services</li></ul></td><td>🔵 Planned</td><td></td></tr><tr><td valign="middle">P2</td><td valign="middle"><strong>DevOps</strong></td><td valign="middle"><p><strong>Autoscalers</strong></p><p></p><ul><li>Addition of HPA or VPA for MOSIP services</li></ul></td><td>🔵 Planned</td><td></td></tr><tr><td valign="middle">P2</td><td valign="middle"><strong>DevOps</strong></td><td valign="middle"><ul><li>Environment Stop and start stabilisation</li></ul></td><td>🔵 Planned</td><td></td></tr><tr><td valign="middle">P2</td><td valign="middle"><strong>DevOps</strong></td><td valign="middle"><p><strong>MOSIP Archive</strong></p><p></p><ul><li>Archival of MOSIP modular databased from time to time</li></ul></td><td>🔵 Planned</td><td></td></tr><tr><td valign="middle">P2</td><td valign="middle"><strong>DevOps</strong></td><td valign="middle"><p><strong>Secret Management</strong></p><p></p><ul><li>Secret Management inside K8's cluster using Vaults</li></ul></td><td>🔵 Planned</td><td></td></tr><tr><td valign="middle">P2</td><td valign="middle"><strong>DevOps</strong></td><td valign="middle"><p><strong>Helm chart upgrade</strong></p><p></p><ul><li>Helm chart upgrade w.r.t Best practices suggestions from AI agents</li></ul></td><td>🔵 Planned</td><td></td></tr><tr><td valign="middle">P3</td><td valign="middle"><strong>DevOps</strong></td><td valign="middle"><p><strong>MOSIP installation without persistence</strong></p><p></p><ul><li>MOSIP installation without persistence, without ingress (Dev kind of setup)<br></li></ul></td><td>🔵 Planned</td><td></td></tr></tbody></table>

***

<details>

<summary><strong>Acronyms</strong></summary>

**ARC** - Android Registration Client

**CTK** - Compliance Tool Kit

**DHI** - Docker Hardened Images

**RC** - Resistration Client

**RASP** - Runtime Application Self-Protection

**HDFS** - Hadoop Distributed File System

**ICAO** - International Civil Aviation Organization

**PKI** - Public Key Infrastructure

**NFIQ 2.0** - NIST Fingerprint Image Quality 2.0

**AID** - Application ID (MOSIP Identifiers)

</details>

