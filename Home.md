# CopyrightLY's Development

## Features and Specifications

Table of planned features per stakeholder. Linked (when available) to their specification based on scenarios.

| STAKEHOLDERS | CREATOR                | REUSER               | USER               | THIRD-PARTY                 |
|--------------|------------------------|----------------------|--------------------|-----------------------------|
| F            | [Claim Authorship](https://github.com/rhizomik/copyrightly/blob/main/e2e/features/1.claim-authorship.feature)       | [Search Claim](https://github.com/rhizomik/copyrightly/blob/main/e2e/features/2.search-claim.feature)         | [Login](https://github.com/rhizomik/copyrightly/blob/main/e2e/features/7.login.feature)           | [Retrieve Claims](https://rhizomik.github.io/copyrightly/graphql/#definition-Manifestation)             |
| E            | [List Own Claims](https://github.com/rhizomik/copyrightly/blob/main/e2e/features/3.list-own-claims.feature)        | [Retrieve Claim](https://github.com/rhizomik/copyrightly/blob/main/e2e/features/4.retrieve-claim.feature)       | [Logout](https://github.com/rhizomik/copyrightly/blob/main/e2e/features/8.logout.feature)     | [Retrieve Claim's Evidence](https://rhizomik.github.io/copyrightly/graphql/#definition-UploadEvidence)   |
| A            | [Upload Evidence](https://github.com/rhizomik/copyrightly/blob/main/e2e/features/5.upload-evidence.feature)        | [List Creator Claims](https://github.com/rhizomik/copyrightly/blob/main/e2e/features/6.list-creator-claims.feature)  | [Add Stake to Claim](https://github.com/rhizomik/copyrightly/blob/main/e2e/features/9.stake-manifestation.feature) | Retrieve Claim's Complaints |
| T            | YouTube Evidence       | Accept Offer         | Remove Stake from Claim               |                             |
| U            | Twitter Evidence       | Negotiate Offer      | Add Credential             |                             |
| R            | Facebook Evidence      | Check Intended Reuse | Disable Credential                   |                             |
| E            | Dataset Evidence       |                      |                    |                             |
| S            | Reuse Offer            |                      |                    |                             |
|              | Negotiate/Accept Offer |                      |                    |                             |
|              | File Complaint         |                      |                    |                             |

## Development Status

### [CopyrightLY's Kanban](https://github.com/rhizomik/copyrightly/projects/1)

### [Solidity Tests Coverage](https://rhizomik.github.io/copyrightly/report/coverage/)

### [Acceptance Testing Results](https://rhizomik.github.io/copyrightly/report/protractor-cucumber_report.html)

### [Deployment](https://copyrightly.rhizomik.net)

## Architecture

<a href="https://rhizomik.github.io/copyrightly/images/architecture.svg" target="_blank">
<img src="https://rhizomik.github.io/copyrightly/images/architecture.png" width="800px" alt="CopyrightLY's Architecture"/>
</a>

### Smart Contracts

<a href="https://rhizomik.github.io/copyrightly/images/smartcontracts.svg" target="_blank">
<img src="https://rhizomik.github.io/copyrightly/images/smartcontracts.svg" width="800px" alt="CopyrightLY's Smart Contracts"/>
</a>