# IPA
## Server
1. Generate Credentials, store securely
2. Set Cloudflare DNS records such that node1.x.y.z points to node1's IP
3. Configure node1's DNS, hostname
4. Install FreeIPA Server onto first node
5. Request/Install LetsEncrypt certificate

## Client
1. Configure nodes' DNS, hostname
2. Install Client

# NFS
1. Add NFS service to host
2. Install NFS server
3. Ensure that all Clients have accounts to access service