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

### Ports:
If OSIS is not deployed on the same machine as a storage node of S3 Connector these ports need to be allowed for incoming requests to storage node: `8500`, `8600`, `8000`

By default, localhost will have access to these ports.

### Update Vault config to allow
If OSIS is not deployed on the same machine as a storage node of S3 Connector, then the IP address of the OSIS machine needs to be added in the S3 interface(`8500`) in the vault config of the storage node being used by OSIS, in this array: https://github.com/scality/Vault/blob/development/7.10/config.json#L13

By default, localhost will have access to these routes.

## Run OSIS

### Prepare OSIS machine
[TODO] add more content here

[TODO] Add steps to deploy OSIS within S3 Connector storage nodes to make it localhost. This will avoid any config changes needed.