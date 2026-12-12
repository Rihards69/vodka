VODKA 0.6.3 with the AMD RDNA 2 world-entry fix from skuza-oss/vodka PR #527 (justr4mzi), applied on top of v0.6.3.

**Fixes (AMD hosts only, VendorId 0x1002; NVIDIA translation, cache keys and heaps are unchanged)**
- Device removal `0x887A0006` on the first frame of the world (RX 6700 XT / RDNA 2): pixel programs whose killed lanes go on with their quad are translated with those lanes leaving at the kill (`LARP_NO_LIVE_QUADS`).
- AMD hosts use the portable 1,000,000-view heap (`LARP_VIEW_HEAP=uncapped|portable` overrides).
- `waveReadLaneFirst` on uniform pixel-shader heap indices (`LARP_HEAP_FIRST_LANE`), the RDNA 2 `NonUniformResourceIndex` rule for `3e7c51f5a390d0f0`, and buffer-only dedicated `getDimensions` handles.

**Status:** built by GitHub Actions from this branch; not tested on hardware by the person who built it. Please report results with your card, driver and `crashes.log`.

Use FSR, not DLSS, on AMD. Run the launcher (`vodka-launcher.exe`) or `vodka.exe run ... --execute`. The first start compiles shaders (10 to 25 minutes).
