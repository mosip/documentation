# Registration v1.4.0-beta.1 and ID Repository v1.4.0-beta.1

**Version**: 1.4.0-beta.1\
**Release Type**: Minor\
**Product**: Registration and ID Repository (REG-IDREPO)

**Released**: <mark style="color:red;">**Coming Soon**</mark>!

### Release Summary

#### Registration and ID Repository 1.4.0-beta.1 Creates Drafts Before ABIS to Reduce Repeated Packet Decryption

This beta changes when Registration Processor creates the ID Repository draft. A new Create Draft stage builds the draft right after the Quality Classifier stage, before ABIS, and the stages after ABIS read identity data from that draft instead of from Packet Manager.

When ABIS is slow, the Packet Manager cache can expire before later stages run, so each waiting packet had to be decrypted again. Reading from the draft removes that repeated work and keeps packet processing steadier. ID Repository adds v2 Draft APIs that keep draft data apart from the live identity until the draft is published.

Lost UIN packets can now get a draft before the resident is identified, and older update packets can no longer overwrite newer identity data. The UIN Generator stage is no longer part of the packet processing flow, so deployments need updated Camel routes. See the migration notes under Enhancements.

**Key Benefits**:

* ✨ Post-ABIS stages read from the ID Repository draft, so a slow ABIS no longer forces a second packet decryption
* ✨ Draft data stays separate from the live identity until it is published, and is removed if the packet is rejected
* ✨ Lost UIN packets can be drafted before the resident is identified through ABIS
* ✨ Reprocessed older update packets can no longer overwrite newer identity data
* ✨ Reports can show which supervisor approved or rejected each packet

### What's New

#### New Features

##### Create Draft Stage

A new stage creates and fills the ID Repository draft right after the Quality Classifier stage, before ABIS.

* **Use Case**: Packets that wait a long time at ABIS can finish the later stages from the draft without decrypting the packet again.
* **Key Capabilities**:
  * Runs for New, Update, Resident Update, Activate, Deactivate and Lost UIN packets
  * Reads identity, documents and biometrics from the packet once, before ABIS
  * Discards and recreates any existing draft when the latest packet is reprocessed
  * Ships in stage-group-2, after the Quality Classifier stage

##### Draft APIs v2

ID Repository adds a v2 set of Draft APIs that store draft files apart from the live identity until the draft is published.

* **Use Case**: Registration Processor can fill a draft early in the flow without placing unpublished data on the live identity path.
* **Key Capabilities**:
  * Stores draft files under a separate draft path, keyed by registration ID
  * Moves files to the live identity path only when the draft is published
  * Removes draft files on discard, so rejected packets leave no data behind
  * Leaves the v1 Draft APIs unchanged

##### Lost UIN Drafts Without a UIN

A draft can now be created for a Lost UIN packet before the UIN is known, and the UIN is added after ABIS identifies the resident.

* **Use Case**: Lost UIN packets follow the same draft-based flow as other packet types instead of waiting for ABIS to return a UIN.
* **Key Capabilities**:
  * Creates a draft with only the demographic fields allowed for Lost UIN packets
  * Adds the matched UIN to the draft after a unique ABIS match
  * Discards the draft and rejects the packet when ABIS finds no match

##### Supervisor Details in Packet Reporting

The anonymous profile now records which supervisor approved or rejected a packet, along with the decision and any comment.

* **Use Case**: Country teams can build supervisor-wise reports of approved and rejected packets with the existing reporting dashboards.
* **Key Capabilities**:
  * Adds supervisorId, supervisorDecision and supervisorComment fields to the anonymous profile
  * Takes the supervisor ID from packet metadata and the decision and comment from the registration record
  * Sends the new fields through the existing anonymous profile, Elasticsearch and Kibana pipeline
  * Needs no database schema change, data migration or Registration Client change
  * Keeps processing and reporting packets that have no supervisor details, including older packets

##### Packet Reprocess Utility

A new utility restarts selected packets from the securezone stage, so operators can run specific packets through processing again.

* **Use Case**: Operators can send chosen packets back through the packet processing flow without reprocessing every packet.
* **Key Capabilities**:
  * Restarts only the packets that you select
  * Starts processing again from the securezone stage

##### Post-ABIS Stages Read From the Draft

Stages that run after ABIS now read identity data from the ID Repository draft instead of from Packet Manager.

| Aspect                | Details                                                                                                                                  |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Previous Behavior** | Post-ABIS stages read identity, documents and biometrics from Packet Manager, which decrypted the packet again if its cache had expired. |
| **New Behavior**      | Post-ABIS stages read the data they need from the draft, and Finalization mainly publishes the draft that is already filled.             |
| **User Impact**       | Long ABIS waits no longer add a second decryption per packet, so Packet Manager stays available for new packets.                         |

##### Protection Against Outdated Update Packets

An older update packet that is reprocessed can no longer overwrite identity data committed by a newer update.

| Aspect                | Details                                                                                                                 |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **Previous Behavior** | A reprocessed older update packet could be published over identity data from a newer update.                            |
| **New Behavior**      | Create Draft does not create a draft for an older packet, and Finalization discards its draft instead of publishing it. |
| **User Impact**       | Resident identity data keeps the most recent committed update, even when older packets are reprocessed.                 |

##### UIN Generator Stage Retired

Draft creation now happens in the Create Draft stage, so the UIN Generator stage is no longer part of the packet processing flow.

| Aspect                 | Details                                                                                                                                                          |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Previous Behavior**  | The UIN Generator stage created the ID Repository draft after ABIS, as part of stage-group-7.                                                                    |
| **New Behavior**       | The Create Draft stage in stage-group-2 creates the draft. Stage-group-7 runs Biometric Extraction, Finalization and Credential Requestor.                       |
| **User Impact**        | Deployments no longer run the UIN Generator stage. The module stays in the repository but is not used at runtime.                                                |
| **Migration Required** | Update the Camel routes in mosip-config to add Create Draft after Quality Classifier and remove UIN Generator. Set the mosip.regproc.create.draft.\* properties. |
| **Applies To**         | Deployments upgrading from 1.3.x                                                                                                                                 |

#### User Stories

| Issue                                                                        | Description                                                                                                   |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| [mosip/registration#2326](https://github.com/mosip/registration/issues/2326) | Draft API integration: new Create Draft stage in the packet processing flow                                   |
| [MOSIP-45074](https://mosip.atlassian.net/browse/MOSIP-45074)                | Enable CRVS to update resident details and submit packets for UIN generation                                  |
| [mosip/registration#2322](https://github.com/mosip/registration/issues/2322) | Track the supervisor ID, decision and comment in registration packet processing for supervisor-wise reporting |

### Bug Fixes

| Issues                                                                         | Bug                                                      | Description                                                                                                                                       |
| ------------------------------------------------------------------------------ | -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| [mosip/registration#2421](https://github.com/mosip/registration/issues/2421)   | Lost and Update UIN packets failed after ABIS            | Fixed post-ABIS processing of Lost and Update UIN packets that failed when the packet data was no longer in the object store.                     |
| [mosip/registration#2402](https://github.com/mosip/registration/issues/2402)   | Resident Update packets failed the outdated-packet check | Fixed the outdated-packet check for Resident Update packets. Recoverable draft errors now send the packet for reprocessing instead of failing it. |
| [mosip/registration#2377](https://github.com/mosip/registration/issues/2377)   | Registration Processor pods restarted repeatedly         | Fixed slow startup and health-check failures that caused Registration Processor pods to restart again and again.                                  |
| [mosip/registration#2442](https://github.com/mosip/registration/issues/2442)   | Packets stayed in progress at ABIS under load            | Fixed packets that stayed in progress at the ABIS stage during load testing with mock ABIS.                                                       |
| [mosip/id-repository#1617](https://github.com/mosip/id-repository/issues/1617) | Adding a UIN to a Lost UIN draft failed                  | Fixed an unknown error that was returned when adding the matched UIN to a Lost UIN draft.                                                         |
| [mosip/id-repository#1645](https://github.com/mosip/id-repository/issues/1645) | Object store failures in the v2 Draft APIs               | Improved how the v2 Draft APIs handle and report errors when an object store operation fails.                                                     |

### Known Limitations

* **Use the same Draft API version, v1 or v2, for every call on a draft. Mixing versions on one draft can leave files missing or left behind.**
* **Supervisor comments are free text and reach the reporting pipeline exactly as the supervisor typed them.**

### Repositories Released

| Repository                                                    | Tag           |
| ------------------------------------------------------------- | ------------- |
| [mosip/registration](https://github.com/mosip/registration)   | v1.4.0-beta.1 |
| [mosip/id-repository](https://github.com/mosip/id-repository) | v1.4.0-beta.1 |

### Compatibility Matrix

| **Repository/ Product** | **Version**  |
| ----------------------- | ------------ |
| MOSIP                   | 1.2.1.1      |
| eSignet                 | 1.4.1        |
| DSL                     | 1.6.0-beta.1 |

### Support & Resources

#### 📚 Documentation

* [Feature Docs](https://github.com/mosip/registration/blob/develop/docs/create-draft-stage-flow.md)
* [API Docs](https://github.com/mosip/id-repository/blob/develop/api-docs/id-repository-identity-service.yml)
