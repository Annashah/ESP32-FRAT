# ESP32-FRAT-002: Unauthenticated Admin Endpoint

**Severity:** Critical | **CWE-306** (Missing Authentication for Critical Function)

## Description
`handleAdmin()` in `vulnerable_node.ino` serves `/admin?action=unlock` and
`/admin?action=reset` with no session, token or password check whatsoever.

## Impact
Any device on the local network can force-unlock the lock or reboot the
device, and the default admin response page also leaks the MQTT broker IP
and username.

## Reproduction
```
curl "http://<device-ip>/admin?action=unlock"
python3 scripts/poc_unauth_admin.py --target <device-ip> --action unlock
```

## Remediation
Require a token-based auth check (e.g. JWT) before executing any `/admin`
action, and strip credential details from the response body.
