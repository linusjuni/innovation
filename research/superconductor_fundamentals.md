# Superconductor Fundamentals

## The Two Defining Properties

All superconductors — regardless of type — must exhibit exactly two observable properties:

### 1. Zero Electrical Resistance

Below a material's **critical temperature (Tc)**, electrical resistance drops to exactly zero. Current flows indefinitely without energy input. This differs from ordinary conductors, whose resistance only approaches zero near absolute zero but never reaches it.

### 2. Meissner-Ochsenfeld Effect

A superconductor actively **expels all magnetic flux** from its interior when cooled below Tc. This is what truly distinguishes a superconductor from a "perfect conductor" — a perfect conductor would trap existing magnetic fields, a superconductor pushes them out entirely. This is also what enables magnetic levitation.

---

## The Critical Temperature (Tc)

Not a property in itself, but a **threshold parameter** — the temperature below which a material enters the superconducting state. Every superconductor has its own Tc:

| Material | Tc | Coolant needed |
|---|---|---|
| Mercury (Hg) | 4.2 K | Liquid helium |
| YBCO (HTS) | ~93 K | Liquid nitrogen (~77 K) |
| MgB₂ | ~39 K | Liquid helium/hydrogen |

---

## What About Electron-Phonon Coupling?

Electron-phonon coupling is the **mechanism** behind conventional (low-temperature) superconductors, explained by **BCS theory** (Bardeen, Cooper, Schrieffer, 1957):

- Electrons form "Cooper pairs" — bound together by interactions with vibrations in the crystal lattice (phonons)
- These pairs condense into a collective quantum state that flows without scattering
- BCS theory successfully predicts Tc, critical magnetic field, and zero resistance for conventional superconductors

**However:** electron-phonon coupling does NOT apply to **high-temperature superconductors (HTS)** like YBCO, which is the material relevant to NKT's superconducting cables. The pairing mechanism in HTS materials is still not fully understood — it involves copper-oxide (CuO₂) planes and is thought to be driven by magnetic interactions, not phonons.

**Conclusion for the NKT context:** electron-phonon coupling is a mechanism of one *class* of superconductors, not a universal criterion. It should not be listed alongside the two defining properties.

---

## Summary: What Must a Superconductor Fulfil?

| Criterion | Universal? | Notes |
|---|---|---|
| Zero electrical resistance below Tc | Yes | Defining property |
| Meissner-Ochsenfeld effect | Yes | Defining property — distinguishes from perfect conductors |
| Electron-phonon coupling (BCS) | No | Only conventional/LTS superconductors — not YBCO/HTS |

---

## Relevance to NKT

NKT's superconducting cables use **HTS materials** (likely YBCO or similar rare-earth copper oxides). These operate at ~77 K, cooled by liquid nitrogen — far more practical than liquid helium required for conventional superconductors. The Meissner effect and zero resistance are what make these cables capable of carrying 5–10x the current of copper at near-zero loss.

---

## Sources

- [Superconductivity – University Physics Volume 3 (UCF Pressbooks)](https://pressbooks.online.ucf.edu/osuniversityphysics3/chapter/superconductivity/)
- [Meissner Effect – Wikipedia](https://en.wikipedia.org/wiki/Meissner_effect)
- [Yttrium Barium Copper Oxide – Wikipedia](https://en.wikipedia.org/wiki/Yttrium_barium_copper_oxide)
- [9.9: Superconductivity – Physics LibreTexts](https://phys.libretexts.org/Bookshelves/University_Physics/University_Physics_(OpenStax)/University_Physics_III_-_Optics_and_Modern_Physics_(OpenStax)/09:_Condensed_Matter_Physics/9.09:_Superconductivity)
- [High-temperature superconductors: underlying physics and applications (arXiv)](https://arxiv.org/pdf/1911.02303)
- [BCS Theory of Superconductivity – IJSAT](https://www.ijsat.org/papers/2026/1/10122.pdf)
