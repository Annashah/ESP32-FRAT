# ESP32-FRAT-001: Hardcoded Credentials

**Severity:** Critical | **CWE-798** (Use of Hard-coded Credentials)

## Description
Firmware stores the admin/MQTT password in plaintext in the compiled binary:
```
String @ 0x402001FC: "admin_password=password123"
```
Also hardcoded in source (`vulnerable_node.ino`): `WIFI_PASSWORD`, `MQTT_PASS`.

## Impact
Anyone who extracts the firmware (UART dump + `strings`/Binwalk) recovers WiFi
and MQTT credentials, giving unauthenticated administrative access.

## Reproduction
```
esptool.py --chip esp8266 --port /dev/ttyUSB0 read_flash 0 detect firmware.bin
strings firmware.bin | grep -i pass
python3 scripts/poc_hardcoded_creds.py --target <device-ip>
```

## Remediation
Store credentials in encrypted NVS, not as compiled-in string literals; verify
via HMAC rather than plaintext comparison.
