# Wonchan Son

AI research engineer. I port published AI models, mostly medical, to the Tenstorrent Blackhole p150a accelerator card with TTNN. 23 ports are public, and all of them run on the card.

**Start here:** [tt-med](https://github.com/1c99/tt-med), one list of 18 ports, mostly medical. 12 of them run from one command line, the other 6 from their own repositories. Outside that list, the newest: [MapAnything](https://github.com/1c99/map-anything-p150), which turns several photos of a scene into metric depth, rays and camera poses. PASS for 2 and 4 views.

**Three to look at**

- [TotalSegmentator](https://github.com/1c99/totalsegmentator-p150): finds the anatomy in CT and MR scans. PASS.
- [GR00T-H](https://github.com/1c99/gr00t-h-p150): NVIDIA's surgical robot policy. PASS. No robot was run with it.
- [Brain-to-Text '25 baseline](https://github.com/1c99/brain2text-t15-p150): turns one participant's recorded brain signals into speech sounds. PASS.

**Does the card compute the right numbers?**

Each port is compared with a full-precision (fp32) run of the same model. The card may be at most 1.5 times as far from fp32 as a bf16 CPU run is, plus a small floor. One compared value outside that limit makes the whole port a FAIL. This checks the port, not whether the model is right. [Method](https://github.com/1c99/tt-med/blob/main/docs/VALIDATION.md)

12 ports are PASS, 9 are FAIL and 2 are NO-DATA (no bf16 reference, so no limit). A FAIL stays on the page: MedSAM and RAD-DINO passed the same check after a fix (a re-measurement, not a new test), and their first FAIL is still shown.

**Work on tt-metal**

- A [test report](https://github.com/tenstorrent/tt-metal/pull/62483#issuecomment-8156100255) on a p150a that confirms AJ0070's conv3d fix. I hit that bug in my nnU-Net port.
- An [issue](https://github.com/tenstorrent/tt-metal/issues/71042) on Gemma-3 precision and a [draft PR](https://github.com/tenstorrent/tt-metal/pull/71673) for part of it.
- One test in singhharsh1708's [PR 71782](https://github.com/tenstorrent/tt-metal/pull/71782).

All of these are still open; nothing is merged yet.

Unofficial ports, not affiliated with Tenstorrent or the models' authors. Research use only. H-optimus-0 was checked with stand-in weights.
