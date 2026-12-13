# Alchemy Factory 1.1.5035 port audit

FountainControl 0.1.9 targets Steam app 3669570, build 27309397, Win64,
UE 5.7.4 CL 51494982. The menu version was checked against the Steam
manifest and the shipping executable fingerprint in the [profile](reference-build.json).
The stock 1161 loader DLL SHA256 was
`f176dc36fd2bc7b8211dde6ba54ade6f66da5c8f3a79e3017a85b45c215e8242`.

## Native comparison

The available inputs were the owned 4963 and 5035 executables and the
fingerprinted 5024 disassembly retained from the previous port. Candidate
search used masked code from 4963 and instruction sequences from 5024.
For each of 22 hooks, eight helpers and 21 research anchors, the new
instruction sequence matched 5024 after normalizing RIP-relative references
and external branch destinations. Internal branch offsets, field displacements,
immediates, registers and instruction boundaries matched. This includes
chained unwind spans and the inspector's 256-byte samples for leaf routines.
The cauldron and trash receivers have identical normalized bodies. Both
distinct entries are hooked with separate original functions.

Checking the profile addresses and direct call/jump edges yielded 398 old
addresses with consistent new destinations. This includes the spatial
lookup used by clone and build, the save worker and completion path, and
the Workshop file upload path. The receiver slot remains +0x570.
No hook signature, struct layout or save format adjustment was needed.
Workshop transport was inspected only.

## Assets and range

Fresh UE4SS CXX, object and mapping dumps were generated locally.
Both fountain headers and the bank and storage panel headers matched 5024.
BeltTD.hpp added a conveyor lift command, its GM method and a queue list
outside the mod's layouts. The bank slider WidgetTree path still resolves.
[Live defaults](fountain-defaults.txt) agree with the predicate constants
and getter behavior. The native oracle separately pins the new hash,
predicate and two stub addresses. See the [upright](fountain-range-verification.json)
and [hanging](hanging-fountain-range-verification.json) reports and
[validation notes](../../validation.md) for runtime coverage.
