# ESP32-FRAT-004: Information Exposure

**Severity:** High | **CWE-200** (Exposure of Sensitive Information)

## Description
`handleInfo()` serves `/info` with no authentication, returning the WiFi
SSID, local IP, signal strength and firmware version as JSON:
```cpp
json += "\"ssid\":\"" + String(WIFI_SSID) + "\",";   // FLAW-06
```

## Impact
Any device on the network can fingerprint and locate the target's WiFi
network without credentials, aiding further attacks (e.g. deauth, rogue AP).

## Reproduction
```
curl http://<device-ip>/info
python3 scripts/poc_info_exposure.py --target <device-ip>
```

## Remediation
Require authentication for `/info`, or strip SSID/IP from the response and
return only non-sensitive status fields.
