# Endpoints and Packets

## Endpoint addresses

An endpoint is identified by its **address byte**:

```
 bit  7   6 5 4   3 2 1 0
     dir  reserved  number
     1=IN           0..15
     0=OUT
```

- **Direction is seen from the host**: IN = device to host (you read), OUT =
  host to device (you write).
- **IN and OUT are distinct endpoints**: `0x01` (EP1 OUT) and `0x81` (EP1 IN)
  are two independent pipes sharing a number.
- **Endpoint 0** is the bidirectional default control endpoint. It always
  exists, has no endpoint descriptor and is shared by all interfaces.
- Besides endpoint 0, a device can have up to 15 IN and 15 OUT endpoints.

| zusb | Returns | For `0x83` |
|---|---|---|
| `endpoint.address()` | Address byte | `0x83` |
| `endpoint.direction()` | `Fields.Direction` | `.In` |
| `endpoint.number()` | Number | `3` |
| `endpoint.transferType()` | `Fields.TransferType` | from `bmAttributes` |
| `endpoint.interval()` | `bInterval` | |

Transfer functions take the **address**, direction bit included:
`readBulk(0x82, ...)`, `writeBulk(0x01, ...)`. zusb checks the bit and
returns `error.InvalidParam` on a mismatch, before reaching the device.

## Max packet size

`wMaxPacketSize` limits one **packet**, not one transfer. Larger transfers
are split into several packets by the host controller.

| Type | Low | Full | High | Super |
|---|---|---|---|---|
| Control | 8 | 8, 16, 32, 64 | 64 | 512 |
| Bulk | n/a | 8, 16, 32, 64 | 512 | 1024 |
| Interrupt | ≤ 8 | ≤ 64 | ≤ 1024 (×3 per µframe) | ≤ 1024 (bursts) |
| Isochronous | n/a | ≤ 1023 | ≤ 1024 (×3 per µframe) | ≤ 1024 (bursts) |

High Speed periodic endpoints encode extra transactions per microframe in bits
12..11:

```zig
const raw = endpoint.descriptor.*.wMaxPacketSize;
const packet_size = raw & 0x07ff;
const per_microframe = ((raw >> 11) & 0x3) + 1;
const bytes_per_microframe = packet_size * per_microframe;
```

## The three layers

### Packets

Every packet starts with a packet id (PID):

| Kind | PIDs | Purpose |
|---|---|---|
| Token | `SETUP`, `IN`, `OUT`, `SOF` | Host announces the next action and the target endpoint |
| Data | `DATA0`, `DATA1` (+ `DATA2`, `MDATA` on High Speed iso) | Payload with CRC16 |
| Handshake | `ACK`, `NAK`, `STALL`, `NYET` | Receiver reports the outcome |

Handshakes explain most behaviour you see from software:

| Handshake | Meaning | What your program sees |
|---|---|---|
| `ACK` | Received correctly | Success |
| `NAK` | Not ready, retry | Call takes longer; forever NAK = `error.Timeout` |
| `STALL` | Unsupported request or halted endpoint | `error.Pipe` |
| `NYET` | High Speed flow control | Nothing, handled by the controller |

### Data toggle

Data packets on an endpoint alternate `DATA0` / `DATA1`. If an ACK is lost
and the host resends, the device sees the same toggle twice and drops the
duplicate. Selecting an alternate setting or clearing a halt resets the
toggle, which is why those must go through the host stack.

### Transactions

Token + data + handshake. An IN transaction: host `IN`, device `DATA1`,
host `ACK`.

### Transfers

What your program requests: "read up to 512 bytes from `0x82`". It ends when:

- the requested length was transferred,
- a **short packet** arrives (less than `wMaxPacketSize`), marking the end
  of the device's message,
- the timeout expires, or an error/stall occurs.

A message that is an exact multiple of the packet size is terminated with a
**zero length packet** (ZLP).

So reads return **the number of bytes actually received**:

```zig
var buffer: [512]u8 = undefined;
const read = try handle.readBulk(0x82, &buffer, 1000);
const message = buffer[0..read];
```

zusb also returns the partial count when a bulk transfer times out after
moving some data.

## Next

[Transfer Types](Transfer-Types) explains how the four kinds of endpoints use
these packets differently.
