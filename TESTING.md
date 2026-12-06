# Verification

- `npm test`: 61/61 tests passed on Node 22.16.0, using mocks and real local Unix socket RPC.
- Python broker checks: mocked DNS, duplicate A records, private and multicast addresses rejected, missing DNS rejected; authorization confirmation and credential handling.
- Worker tests: all pinned addresses must route through tun0; Java original hostname retained for handshake options.
- JavaScript, Python, shell syntax checked.
- No live provider profiles, Microsoft credentials, root namespace setup or actual Minecraft connections tested. The environment lacks CAP_NET_ADMIN and CAP_SYS_ADMIN. Browser interactions and installed protocol library behavior not tested here.
