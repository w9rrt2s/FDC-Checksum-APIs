# FDC32 — Feedback Diffusion Checksum

A checksum algorithm that detects corruption and corrects it. Built in C++, delivered through a Telegram Bot API.

FDC32 started from a simple observation: CRC32 tells you something is wrong, but it doesn't tell you where, and it can't do anything about it. You're stuck requesting a retransmission, assuming one is even available. That's a problem in any context where bandwidth costs money, latency matters, or the original data source is gone.

This project addresses that gap directly.

---

## The Problem with CRC32

CRC32 is a 32-bit cyclic redundancy check. It works by processing input one byte at a time through a polynomial division, producing a checksum that changes predictably when the input changes. The algorithm is fast, well-understood, and widely supported. It's also limited in ways that matter.

A CRC32 mismatch tells you the data is corrupted somewhere. It doesn't tell you where. For a 2 MB file, that means the entire file is suspect. Even if you know the CRC is wrong, you can't recover the original data from the checksum alone. You need the source to retransmit. And because CRC32 uses linear polynomial arithmetic, it's straightforward to construct two different inputs that produce the same checksum — a known weakness that matters in security-sensitive contexts. Each iteration also handles only one byte, which leaves significant throughput on the table on modern 64-bit processors.

These aren't theoretical concerns. In satellite communications, a single bit flip from radiation noise forces a full retransmission. In embedded systems with limited flash memory, a corrupted byte in a firmware image can brick a device if there's no recovery mechanism. In secure file transfer, a collision attack on a checksum can be used to substitute a malicious file for a legitimate one.

FDC32 was designed to handle these scenarios.

---

## How FDC32 Works

### Double Helix Architecture

FDC32 processes data through two parallel strands simultaneously. Each strand computes its own checksum state over the input, but they don't operate independently. After processing each block, a cross-mix function combines both states and feeds the result back into each strand for the next iteration.

This creates a feedback loop where each strand's state depends on the entire processing history of both strands. The practical consequence is that the two strands diverge in different ways when corruption occurs. By comparing how each strand's expected state differs from its actual state, the algorithm can triangulate the exact position of a corrupted byte.

A single checksum strand cannot distinguish between corruption at position N and corruption at position M if they produce the same checksum shift. Two interdependent strands can, because the cross-mixing ensures that the same corruption at different positions produces different divergence patterns in each strand.

### Single-Byte Self-Correction

When the computed FDC32 hash doesn't match the expected hash, the algorithm doesn't just report a mismatch. It uses the divergence between the two strands to identify the exact byte position of the corruption and compute the original value.

This works for single-byte corruption. The dual-strand structure provides enough information to resolve the corruption to a specific position and original value without any external reference. No retransmission required.

Consider a satellite link transmitting a firmware update. A single byte flips due to noise. CRC32 would flag the entire update as corrupted and require a full retransmission, which costs time and bandwidth. FDC32 identifies the flipped byte, corrects it, and the firmware is intact. The same principle applies to any channel where retransmission is expensive or unavailable.

### Block Fusion

Instead of processing one byte per iteration, FDC32 processes four bytes per iteration. On a 64-bit processor, this means the algorithm can leverage the full width of a 32-bit register for each strand's state updates without the overhead of byte-by-byte accumulation.

This doesn't just improve throughput. Processing four bytes at a time means the cross-mixing function has more state to work with per iteration, which strengthens the avalanche properties of the checksum. A change in any single input byte affects the state of both strands more aggressively than it would in a byte-by-byte scheme.

### Collision Resistance

CRC32's linear polynomial structure makes it vulnerable to collision construction. Given a target checksum, it's computationally trivial to find a different input that produces the same output. FDC32 addresses this through non-linear cross-mixing between the two strands.

The cross-mix function applies non-linear transformations (inspired by S-box substitution in block ciphers) to the combined state before feeding it back. This means that small changes in the input produce large, unpredictable changes in the output state of both strands. The avalanche effect is strong: changing one bit in the input affects the state of both strands significantly.

Additionally, because the output is determined by two interdependent strands, an attacker would need to find a collision in both strands simultaneously. The cross-mixing ensures that the strands are not independent, so finding a collision in one strand doesn't help with finding a collision in the other. The combined search space is significantly larger than CRC32's single polynomial.

---

## Privacy

FDC32 operates under a Zero Data Retention policy. Files sent to the API are processed entirely in volatile memory. Nothing is written to disk. There is no database, no object storage, and no logging system connected to the checksum engine.

When a file is received, it is held in RAM, the checksum is computed, and the file is purged from memory immediately. No file contents, names, or metadata are logged or stored. The data exists on the server only for the duration of the computation.

This is an architectural guarantee, not a configuration choice. The processing pipeline does not have a persistence layer. There is no toggle to turn on logging, no backup mechanism, and no way to inspect past operations after the fact.

---

## Getting Started

The FDC32 algorithm is exposed through a Black Box API. You send data in, you get a checksum back. The internal implementation is not exposed.

**Test the bot** — Send any file to [@fdc_checksum_bot](https://t.me/fdc_checksum_bot) on Telegram. You'll receive an FDC32 hash instantly. No registration, no account, no cost.

**Get API access** — 10,000 operations for $19 at [ko-fi.com/fdc32](https://ko-fi.com/fdc32)

**Activate** — Send `/activate YOUR_API_KEY` to the bot. Your balance loads immediately. Each file you send for verification counts as one operation.

Other commands: `/start` to initialize, `/help` for usage info, `/balance` to check remaining operations, `/status` for account details.

---

## Enterprise

For on-premise deployment, volume pricing, custom integrations (REST API, SDK bindings, direct library access), or extended-precision variants (FDC64), open an issue or contact the maintainer through the bot.

---

## License

FDC32 is proprietary software. The algorithm and its implementation are protected intellectual property. API access is granted under the terms of service purchased with your API key. Unauthorized reproduction, reverse engineering, or redistribution is prohibited.
