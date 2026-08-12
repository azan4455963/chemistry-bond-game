# BOND

> Build molecules with your hands and discover that **shape explains everything**.

A 3D chemistry game for ages 11-14 that runs in one HTML file. No install, no
account, no headset.

**Play:** open `index.html` through any web server, or visit the deployed link.

## What it does

The child assembles atoms into molecules in three dimensions, then **tests what
they built**. Water beads into drops because it is bent. Carbon dioxide is a gas
because it is straight. Same three atoms, completely different behaviour - and
that only makes sense in 3D.

- **179 real compounds** across five chapters and 31 levels
- **Real VSEPR geometry** - bent 104.5 deg, linear 180 deg, tetrahedral 109.5 deg, pyramidal 107 deg
- **Polarity derived from Pauling electronegativity**, so CO2 comes out non-polar
  because its two bond dipoles genuinely cancel - it is calculated, not hard-coded
- **Undo, redo and bond-breaking** - click any bond to remove it
- **Guided demo** that runs inside the lab and never clicks for the player
- **Cinematic completion** with the real bond angle drawn in 3D
- **Molecular view** with charge clouds and dipole arrows

## Built with

Three.js r169 from a CDN. Every mesh, texture, animation and sound is generated
in code - there are no asset files. Progress is stored in `localStorage`.

All 179 molecules were verified to build and solve with no console errors.
