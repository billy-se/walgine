wal-engine

A deterministic, crash-safe Write-Ahead Log (WAL) storage engine built from scratch in Go.

Problem Statement

In-memory state is fast but volatile—a sudden power loss or SIGKILL wipes unpersisted data. Traditional random disk writes bottleneck throughput. wal-engine bridges this gap by appending binary records sequentially to disk with hardware-level fsync guarantees, allowing exact state reconstruction after unexpected crashes.

Core Architecture Goals

• Sequential Append-Only Writes: Maximize disk I/O throughput without random seeks.
• Binary Record Framing: Fixed-header layout (CRC32 + Timestamp + KeySize + ValSize + Payload) to detect torn writes.
• Crash Recovery & Tail Truncation: On startup, replay valid records into memory and cleanly truncate corrupted half-written tail entries caused by power cuts.
• Segment Rotation & Compaction: Split logs into bounded segment files and compact stale keys without blocking active writes.

Implementation Roadmap


Phase 1: Binary Framing & Serialization

• [ ] Initialize Go module (github.com/billy-se/wal-engine) and clean package layout (internal/wal, cmd/stress).
• [ ] Define fixed-size binary record header using encoding/binary (BigEndian/LittleEndian).
• [ ] Implement CRC32 (IEEE) checksum calculation covering timestamp, sizes, key, and value bytes.
• [ ] Write unit tests verifying round-trip encoding, decoding, and bit-flip corruption detection.

Phase 2: Sequential Writer & Durability

• [ ] Build append-only file writer with configurable fsync policies (every write vs. periodic batch flush).
• [ ] Guard concurrent appends with strict mutex synchronization and pre-allocated byte buffers.
• [ ] Benchmark raw sequential write throughput (ops/sec and MB/s) on local SSD.

Phase 3: Crash Recovery & Tail Truncation

• [ ] Implement startup log scanner to sequentially read and validate records from byte offset 0.
• [ ] Detect torn/incomplete tail records caused by sudden power loss and truncate the file cleanly at the last valid offset.
• [ ] Reconstruct the latest in-memory key-value index from replayed records.

Phase 4: Segment Rotation & Compaction

• [ ] Split active WAL files automatically once a configurable segment size threshold (e.g., 16 MB) is reached.
• [ ] Build background log compaction to merge immutable segments and drop overwritten or deleted keys safely.
• [ ] Implement atomic manifest/segment swap so active writes never block or lose durability during compaction.

Phase 5: Chaos & SIGKILL Verification

• [ ] Create a chaos stress harness that spawns writer processes under heavy load and terminates them randomly with SIGKILL (kill -9).
• [ ] Verify 100% recovery of all acknowledged writes across 50+ consecutive crash-restart cycles.