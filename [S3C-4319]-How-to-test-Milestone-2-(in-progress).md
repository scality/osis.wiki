# Deployment Instructions

## Known issues

## Prepare S3 Connector

### Install RING v8.4 + S3Connector

- Documentation: https://documentation.scality.com/RING/8.4.0/index.html
- Package: https://packages.scality.com/stable_ori_8403


- [Alternate] Use install CI to install RING and S3 Connector: https://scality.atlassian.net/wiki/spaces/OS/pages/1528496133/How-to+deploy+RING+S3Connector+on+scality.cloud+using+installci

- Upgrade S3C using this package(generated via Fedenration CI, v7.10 is not GA): https://eve.devsca.com/github/scality/federation/artifacts/builds/github%3Ascality%3Afederation%3Astaging-7.10.0.0.r210518092558.cbdc9c9.pre-merge.00011985/s3-offline-centos7-7.10.0.0.tar.gz
- Documentation: https://documentation.scality.com/S3C/7.9.0/installation/upgrading_s3c/Upgrading_from_7.4.X_to_7.4.X.html

Note: For credentials to download packages, please contact it@scality.com

## Run OSIS

### Prepare OSIS machine
[TODO] add more content here

[TODO] Add steps to deploy OSIS within S3 Connector storage nodes to make it run on localhost. This will avoid any security config changes needed.

## Configure OSIS and S3 Connector

### Prepare Network

Attach a public Floating IP to the storage node on which OSIS is deployed.

[TODO] add ports needed for communication between VMware OSE and storage node (OSIS + S3 + Vault). 