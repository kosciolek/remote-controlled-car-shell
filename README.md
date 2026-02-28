# Protocol

The address of (at least my) car is `366EC807-ABFF-EF69-A69A-588F324A6A1C`.

The characteristic controlling the vehicle is `0000fff1-0000-1000-8000-00805f9b34fb`.

Values to write:

- **Stop:** `01 00 00 00 00 00 00 00`
- **Forward:** `01 01 00 00 00 00 00 00`
- **Backward:** `01 00 01 00 00 00 00 00`
- **Turn Left:** `01 00 00 01 00 00 00 00`
- **Turn Right:** `01 00 00 00 01 00 00 00`
- **Lights:** `01 00 00 00 00 01 00 00`
- **Turbo:** `01 00 00 00 00 00 00 01`

You can OR these values. For example, to drive forward while turning left, with both lights and turbo enabled, send `01 01 00 01 00 01 00 01`. When you want to stop turning left and just go forward, with only turbo on (and no lights), send `01 01 00 00 00 00 00 01`.

Lights and Turbo don't have switch on/off commands, they need to be continuously set to `01` in each packet in which they're supposed to be enabled.

Sending `00` the initial byte also works, and doesn't seem to anything, but original sniffed packets sent always sent `01`.

Scanned services and characteristics:

```
Connecting to 366EC807-ABFF-EF69-A69A-588F324A6A1C...
  Service 00006936-0000-1000-8000-00805f9b34fb: <-- NO IDEA WHAT THIS IS
    Characteristic 0000fe01-0000-1000-8000-00805f9b34fb handle: 5 (props: ['write', 'write-without-response', 'notify'])
      Value: [no read access]
  Service 0000fff0-0000-1000-8000-00805f9b34fb: <-- MAIN CHARACTERISTIC
    Characteristic 0000fff1-0000-1000-8000-00805f9b34fb handle: 9 (props: ['write', 'write-without-response', 'notify'])
      Value: [no read access]
    Characteristic 0000fff2-0000-1000-8000-00805f9b34fb handle: 12 (props: ['notify'])
      Value: [no read access]
  Service 0000180f-0000-1000-8000-00805f9b34fb: <-- BATTERY
    Characteristic 00002a19-0000-1000-8000-00805f9b34fb handle: 16 (props: ['read', 'notify'])
      Value: bytearray(b'8')
```
