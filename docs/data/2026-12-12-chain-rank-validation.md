# Negative chain-rank validation (#46)

Negative chain follow-up ranks now produce an allocation issue before the
chain-owner skip. Invalid skill investment remains unknown; positive chain
follow-ups still add no separate purchase cost. Input builds are not modified.

Validation: the public level_progression regression failed before the fix on
December 5. On December 12, all 35 allocation and Qt-free bundle tests passed.
Pytest emitted cleanup warnings for an older locked temporary directory; no
manual cleanup was attempted. The regenerated archive has 42 members, all
byte-identical to app sources/data, and its manifest fingerprint matches the
bundler. Only allocation_resources.py changes inside the source payload.

No frontend behavior, refund policy or reset calculation was added. Full
same-gear redistribution remains unfinished. No merge or deployment performed.
