# PROFINET RT Frame Layout Investigation

## Objective

The purpose of this investigation was to independently inspect the
existing normal and attack PCAP captures using TShark and verify
how the PROFINET RT dissector interprets FrameID, CycleCounter,
DataStatus and TransferStatus.

## Environment

- Operating System: Kali Linux
- TShark version: 4.6.3
- Protocol: PROFINET Real-Time
- EtherType: 0x8892

## Capture Inspection

The first 10 frames of each capture were inspected.

| Capture | FrameID | CycleCounter | DataStatus | TransferStatus |
|---|---|---|---|---|
| Normal | 0x8001 | 0 | 0x00 | 0 |
| Replay | 0x8001 | 0 | 0x00 | 0 |
| Spoof | 0x8001 | 0 | 0x00 | 0 |
| Malformed | Multiple values | 0 where decoded | 0x00 where decoded | 0 where decoded |

## Observations

The normal generator increments its CycleCounter in Python. However, TShark reports zero for every inspected normal frame.
The replay and spoof captures show the same trailer values. The replay script preserves the original frame contents, the spoof script maintains separate counters for its fake MAC addresses.

The malformed capture contains five FrameID values:

- 0x0001
- 0xFFFF
- 0x7000
- 0xC500
- 0x0800

TShark does not display cyclic trailer fields for every
malformed FrameID. This is because the dissector classifies
FrameIDs and only decodes the cyclic trailer for cyclic frames.

In particular, 0x0800 and 0xC500 fall within cyclic FrameID
allocations in the Wireshark dissector. They should not be
treated as universally invalid FrameIDs.

## Main Finding

The original frame builder places CycleCounter, DataStatus
and TransferStatus immediately after FrameID, followed by
the IO payload.

The Wireshark PROFINET RT dissector reads these fields from
the end of the cyclic PDU.

Consequently, the final bytes of the generated frames are
zero-filled, and TShark reads zero for the cyclic trailer.

The generator, verifier and extractor shared the original
field-layout assumption. Their agreement did not independently
establish protocol conformance.

## Conclusion

The frame-layout discrepancy has been reproduced in all
four existing captures.

The original V1 captures are retained as evidence.
The generator, verifier and extractor require correction
before the dataset can be treated as representing conformant
cyclic PROFINET RT traffic.

No implementation changes were made during this investigation.
