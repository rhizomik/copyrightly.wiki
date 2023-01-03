# CopyrightLY's Development

## Features and Specifications

Table of planned features per stakeholder. Linked (when available) to their specification based on scenarios.

<table>
<thead>
  <tr>
    <th>STAKEHOLDERS</th>
    <th>CREATOR</th>
    <th>REUSER</th>
    <th>USER</th>
    <th>THIRD-PARTY</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>F</td>
    <td><a href="https://github.com/rhizomik/copyrightly/blob/main/e2e/features/01.claim-authorship.feature">Claim Authorship</a></td>
    <td><a href="https://github.com/rhizomik/copyrightly/blob/main/e2e/features/02.search-claim.feature">Search Claim</a></td>
    <td><a href="https://github.com/rhizomik/copyrightly/blob/main/e2e/features/07.login.feature">Login</a></td>
    <td><a href="https://api.studio.thegraph.com/query/1303/copyrightly-goerli/0.0.2/graphql?query=%7B+manifestations+%7B%2C%0A++hash%0A++title%0A%7D+%7D">Retrieve Claims</a></td>
  </tr>
  <tr>
    <td>E</td>
    <td><a href="https://github.com/rhizomik/copyrightly/blob/main/e2e/features/03.list-own-claims.feature">List Own Claims</a></td>
    <td><a href="https://github.com/rhizomik/copyrightly/blob/main/e2e/features/04.retrieve-claim.feature">Retrieve Claim</a></td>
    <td><a href="https://github.com/rhizomik/copyrightly/blob/main/e2e/features/08.logout.feature">Logout</a></td>
    <td><a href="https://api.studio.thegraph.com/query/1303/copyrightly-goerli/0.0.2/graphql?query=%7B+uploadEvidences+%7B%0A++%09id%0A++%09evidenced%0A%09%7D%0A++youTubeEvidences+%7B%0A++++videoId%0A++++evidenced%0A++%7D%0A%7D%0A">Retrieve Claim's Evidence</a></td>
  </tr>
  <tr>
    <td>A</td>
    <td><a href="https://github.com/rhizomik/copyrightly/blob/main/e2e/features/05.upload-evidence.feature">Upload Evidence</a></td>
    <td><a href="https://github.com/rhizomik/copyrightly/blob/main/e2e/features/06.list-creator-claims.feature">List Creator Claims</a></td>
    <td><a href="https://github.com/rhizomik/copyrightly/blob/main/e2e/features/09.stake-manifestation.feature">Add Stake to Claim</a></td>
    <td><a href="https://api.studio.thegraph.com/query/1303/copyrightly-goerli/0.0.2/graphql?query=%7B%0A++stakes+%7B%0A++++staker+%7B%0A++++++id%0A++++%7D%0A++++item+%7B%0A++++++title%0A++++%7D%0A++++staked%0A++++token+%7B%0A++++++symbol%0A++++%7D%0A++%7D%0A++pricePoints+%7B%0A++++price%0A++++timestamp%0A++%7D%0A%7D">Retrieve CLY Token Details</a></td>
  </tr>
  <tr>
    <td>T</td>
    <td><a href="https://github.com/rhizomik/copyrightly/blob/main/e2e/features/11.youtube-evidence.feature">YouTube Evidence</a></td>
    <td>Check Intended Reuse</td>
    <td><a href="https://github.com/rhizomik/copyrightly/blob/main/e2e/features/10.unstake-manifestation.feature">Remove Stake from Claim</a></td>
    <td><a href="https://api.studio.thegraph.com/query/1303/copyrightly-goerli/0.0.2/graphql?query=%7B%0A++copyrightLYNFTs+%7B%0A++++tokenId%0A++++tokenUri%0A++++manifestation+%7B%0A++++++title%0A++++%7D%0A++%7D%0A%7D">Retrieve CLY NFTs Details</a></td>  </tr>
  <tr>
    <td>U</td>
    <td><a href="https://github.com/rhizomik/copyrightly/blob/main/e2e/features/12.nft-minting.feature">License NFT</a></td>
    <td></td>
    <td>Add Credential</td>
    <td>Retrieve Claim's Complaints</td>
  </tr>
  <tr>
    <td>R</td>
    <td>File Complaint</td>
    <td></td>
    <td>Disable Credential</td>
    <td></td>
  </tr>
  <tr>
    <td>E</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>S</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
</tbody>
</table>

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
<img src="https://rhizomik.github.io/copyrightly/images/smartcontracts.svg" width="1200px" alt="CopyrightLY's Smart Contracts"/>
</a>