# Minecraft server

Setup for a Minecraft server with Fabric on an Oracle Cloud Always Free A1 VM.

`cloud-init.yaml` installs Java, Caddy, Fabric with server-side mods, BlueMap with a live web map, and a backup timer. `provision.sh` launches the VM and attaches a reserved public IP. [AGENTS.md](AGENTS.md) describes the full setup.

## Fork and self-host

1. Replace each `ola-vassbotn.no` domain in `cloud-init.yaml` with your domain. Remove the `venneguessr` site from the Caddyfile. It belongs to another app.
2. Point an A record for your domain to the reserved public IP.
3. To use your own resource pack, replace `resource-pack.zip`. Then set `resource-pack-sha1` in `cloud-init.yaml` to the output of `shasum -a 1 resource-pack.zip`.
4. In Oracle Cloud, create a VCN, an internet gateway, a route table, a public subnet and a reserved public IP. Create a security list that opens TCP ports 22, 80, 443 and 25565.
5. Configure the OCI CLI with a profile named `API` in `~/.oci/config`.
6. Copy `oci-ids.env.example` to `.notes/oci-ids.env` and fill in the OCIDs and the IP. `provision.sh` adds `INSTANCE` after the launch.
7. Run `./provision.sh`. Set `AD` to your availability domain and `IMAGE` to an Ubuntu ARM image OCID in your region. Set `SSH_KEY` if your public key is not `~/.ssh/id_ed25519.pub`.

The server has a whitelist. Add a player with `ssh ubuntu@<your-domain> 'sudo mc "whitelist add <name>"'`.
