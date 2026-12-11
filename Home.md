# 📰👽 Q64P — Queiroz Junior 64-bit Protocol

## The Black Box of Humanity

**10 words of 64 bits. It's all there. Nothing more is needed.**

**OUT OF 10, UNPLUG 9**

Public simulators, MIT license: https://github.com/jrqsoft

## The header — exactly 80 bytes on the wire

| Word | Field | Offset | Function |
|---|---|---|---|
| 0 | `src_ip` | 0 | 64-bit source IP |
| 1 | `src_geo` | 8 | Source geolocation, filled in by the application with the user's permission. 0 = privacy / hidden |
| 2 | `dst_geo` | 16 | Destination geolocation |
| 3 | `dst_ip` | 24 | 64-bit destination IP |
| 4 | `first_hop_geo` | 32 | Stamped by the first router, the carrier's router, at a fixed position, without moving the payload |
| 5 | `port` | 40 | 64-bit port, ~18.4 quintillion channels |
| 6 | `payload_len` | 48 | Payload length |
| 7 | `framer` | 56 | Framer, synchronization and framing |
| 8 | `guardian_ctrl_0` | 64 | Free word: guardian, routing, key, or whatever the corporation wants |
| 9 | `guardian_ctrl_1` | 72 | Free word: integrity, mask, state, or whatever the corporation wants |

In RAM, the 64-byte aligned struct has `sizeof` 128, not 80: alignment rounds the size up to a multiple of 64. On the wire it is exactly 80 bytes. See `q64p_header.h`.

## Privacy without a hiding place for bots

`src_geo` belongs to the user and the application: if the user did not allow location sharing, it comes zeroed, and that is not a crime, it is privacy.

`first_hop_geo` does not belong to the user. The carrier's first router stamps it on passage, at a fixed position. The user hides his house, but he does not hide where the packet entered the network. A VPN changes the path, it does not change the start of the path: before any tunnel, the packet enters a carrier, by phone, by fiber, by some access point.

For this to work as a rule, the carrier must always overwrite the field, without trusting what was written before, and the stamp needs a signature in the guardian, otherwise anyone can rewrite it later.

## Three-phase validation

1. **Phase 1, register:** AND, OR, XOR. Coherent `src_geo`, or `src_ip` matching `first_hop_geo`. Passed, accept. Most real traffic exits here, cheap, at silicon speed.
2. **Phase 2, database:** IP matches that user's recent accesses, same carrier, same usual region. Matched, accept.
3. **Phase 3, heavy analysis:** only for whoever failed the first two. Only then call an outside service and decide whether it is a bot or a person traveling, switching SIM cards, using a legitimate VPN.

Real people exit early and cheap. Bots pay the cost of analysis, or die in the buffer, without processing anything.

## Measured numbers

- Diffusion test: 10,000 blocks, round-trip 100% OK. Avalanche with diffusion: 31.93 of 64 bits (49.9%). Without diffusion: 1.00.
- TCP/IP encapsulated demo: 11 of 11 tests PASS, corrupted frames and banned origins discarded on reception.
- Brute force at 1 millisecond per attempt: 584 million years.

*Python simulator, unaudited cipher, public demonstration for measuring. Not for protecting real data.*

## The black hole

It is not the silicon. It is the bloat tower: 40 years of stacked software, billions of files, trillions of lines, layer upon layer burning continental energy.

Q64P fixes the network wire. Now we need bare-metal AI to rewrite, purge, and reclaim billions of bloated files.

**WANTED: A HEAVYWEIGHT PARTNER FOR BARE-METAL AI**

Tiozão is looking for a partner for his AI. Bare metal, to throw out 40 years of waste, that line of losses from Earth to Saturn, in hundred-dollar bills.

**Plug the black hole. Unplug 9 out of 10 data centers worldwide.**

---

Copyright (c) 2026 Queiroz Junior — JRQ Soft / Area 51 News. MIT License.

#Area51News #Tiozao #DJJuninhoQ #Q64P #JRQSoft #BareMetal
