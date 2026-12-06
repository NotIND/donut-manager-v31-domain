# Donut Manager 3.1 — Domain VPN

For Minecraft servers explicitly permitting automated clients and VPN use. Five isolated VPN slots, each with a maximum of five assigned profiles. Java and Bedrock tabs; dashboard upload of authorized OpenVPN files and credentials. A saved, route-ready VPN is mandatory to start bots. No direct fallback from isolated workers.

New: accept fully qualified domains or public IPv4 in dashboard server settings. The root helper resolves and pins public IPv4 records at save. Namespace firewalls permit those IPv4 records at the configured explicit ports. Java uses the first pinned IPv4 and keeps the original handshake hostname; Bedrock retains its hostname with namespace-local hosts mapping. SRV and IPv6 endpoints are not supported. Disconnect all slots, resave server settings and reconnect when DNS changes.

Use `INSTALL_3.1.txt` for GitHub and VPS update commands; this is an in-place update preserving saved accounts and local Bedrock patches. Never commit credentials, runtime files or data to GitHub.

Run `bash scripts/verify-vpn-egress.sh` on the VPS after connecting all five VPNs to verify public IPv4 uniqueness. Capacity is enforced per slot, not by public IP; duplicate detection is a manual preflight, not a continuous shared-IP quota.

Automated tests do not verify real VPN services, Java/Bedrock login or all 25 simultaneous accounts. Start one authorized account and verify with server logs.
