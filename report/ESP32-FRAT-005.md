# ESP32-FRAT-005: No TLS Enforcement

**Severity:** High | **CWE-319** (Cleartext Transmission of Sensitive Information)

## Description
MQTT is configured on plain port 1883 with no TLS:
```cpp
const int MQTT_PORT = 1883;  // no TLS
mqttClient.connect(MQTT_CLIENT, MQTT_USER, MQTT_PASS);  // FLAW-02: sent in plaintext
```

## Impact
Anyone sniffing the network captures MQTT credentials and all lock
status/command traffic in cleartext.

## Reproduction
```
tcpdump -i eth0 -n "tcp port 1883" -w traffic.pcap
python3 scripts/mqtt_sniffer.py --interface eth0 --broker-ip <broker-ip> --output traffic.pcap
```
Existing `mqtt_sniffer.py` already demonstrates this; no separate exploit
script is needed, since the flaw is an absence rather than an active bypass.

## Remediation
Use MQTT over TLS (port 8883) with certificate validation, or a VPN/WireGuard
tunnel if the broker can't support TLS.
