# ESP32-FRAT-006: MQTT Injection

**Severity:** Medium | **CWE-20** (Improper Input Validation)

## Description
`mqttCallback()` executes any payload published to `home/lock/cmd` with no
sender authentication or input validation:
```cpp
if (msg == "unlock") { ... }
else if (msg == "lock") { ... }
```

## Impact
Anyone who can reach the broker (plaintext, per ESP32-FRAT-005) can publish
to the command topic and operate the lock without ever touching the HTTP
interface or the admin panel.

## Reproduction
```
mosquitto_pub -h <broker-ip> -t home/lock/cmd -m unlock
python3 scripts/poc_mqtt_injection.py --target <broker-ip> --command unlock
```

## Remediation
Require the MQTT client to authenticate per-topic (ACLs) and validate/limit
the accepted command payloads rather than matching raw strings.
