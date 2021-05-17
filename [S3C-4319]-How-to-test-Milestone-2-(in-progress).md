# Deployment Instructions

## Known issues

## Prepare S3 Connector

### Download S3 Connector package:

```sh
# set password for packages.scality.com

CREDS='username:password' 
curl -u "$CREDS" <URL for S3 Conector package>
```

[TODO] add a link for S3 Connector.

### Install S3 Connector
Follow this documentation to install S3 Connector.

[Alternate] Use install CI to install RING and S3 Connector 

[TODO] make confluence page and add a link here for install CI -> Anurag.

## Run OSIS

### Prepare OSIS machine
[TODO] add more content here

[TODO] Add steps to deploy OSIS within S3 Connector storage nodes to make it run on localhost. This will avoid any security config changes needed.

## Configure OSIS and S3 Connector

### Prepare Network

Attach a public Floating IP to the storage node on which OSIS is deployed.

[TODO] add ports needed for communication between VMware OSE and storage node (OSIS + S3 + Vault). 