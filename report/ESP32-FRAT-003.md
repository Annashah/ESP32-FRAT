# ESP32-FRAT-003: Buffer Overflow (strcpy)

**Severity:** High | **CWE-120** (Classic Buffer Overflow)

## Description
`handleCmd()` copies the `c` POST parameter into a fixed 64-byte buffer with
no length check:
```cpp
char cmdBuffer[64];
strcpy(cmdBuffer, cmdArg.c_str());  // FLAW-05
```

## Impact
Any payload over 63 bytes overflows `cmdBuffer`, corrupting adjacent memory;
on this architecture this can crash or reboot the device, and in principle
overwrite a return address for code execution.

## Reproduction
```
python3 scripts/fuzz_cmd_overflow.py --target <device-ip>
```
The fuzzer increments payload length and reports where the device stops
responding, which should land just past 63 bytes.

## Remediation
Replace `strcpy` with `strncpy(cmdBuffer, cmdArg.c_str(), sizeof(cmdBuffer) - 1)`
and validate `cmdArg.length()` before copying.
