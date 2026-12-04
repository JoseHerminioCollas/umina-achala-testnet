# umina-achala-testnet

Everything for minting Umiña and Achala NFTs on Hedera **testnet**: the form posts, and the images and documents they name. They are not the real products for the site: real stones and jewelry are sourced under umina-achala/umina-achala-web#94. Plan and checklist: umina-achala/umina-achala-chain#22 ("Test images").

This is its own repo, beside the other Umiña Achala repos, so a client site can use the images later without the chain code.

## Use from umina-achala-chain

The chain repo reads `testnet/`, which is a symlink to this repo (git-ignored there):

```bash
cd ~/projects/umina-achala/umina-achala-chain
ln -s ../umina-achala-testnet testnet
node src/mint/mintNFT.js --form testnet/chrysocolla_a.json --dry-run
node src/mint/mintNFT.js --form testnet/achala_a.json --token achala --dry-run
```

A post names its files by bare name (`"file": "chrysocolla_a1.jpg"`), relative to the post, so posts sit beside their images here. A copy of a post written into the chain repo's `generated/` must point them at `../testnet/` instead (see `umina-achala-documents/scripts.md`).

## Naming

All files sit at the top level, no folders: `<stone_type>_<stone letter><photo number>.<ext>`. `stone_type` is the id from `umina-achala-chain/schema/stone-types.json`; the letter is the stone (a, b, c…); the number is the photo of that stone. A stone's form post is `<stone_type>_<letter>.json`; an Achala's is `achala_<letter>.json`. A source image not yet worked in GIMP has no number (`quartz_a.jpg`). Each stone has its own GIMP file, `<stone_type>_<letter>.xcf`; stones cut from one group photo share `<stone_type>_master.xcf`. The GIMP file keeps the source image as a layer, so once a stone is worked its source `.jpg` is deleted.

```
chrysocolla_a.json                 stone A's form post
achala_a.json                      Achala A's form post (a pendant with chrysocolla A)
chrysocolla_a1.png                 stone A, photo 1: main_image, transparent
chrysocolla_a1.jpg                 stone A, photo 1 on white (not used since umina-achala-chain#42)
chrysocolla_a2.png                 stone A, photo 2 (images[0])
chrysocolla_a3.png                 stone A, photo 3
chrysocolla_a_mining-permit.pdf    stone A's documents
chrysocolla_a_store-receipt.pdf
agate_a_3d-model.glb               a 3D model, also listed in documents
chrysocolla_master.xcf             GIMP file with the group photo the stones were cut from
```

Photo descriptions in the form posts: "Front view", "Back view", "Side view" when the stone has a face; otherwise by rotation from photo 1, e.g. three photos turned 0°, 120° and 240°: "View 1 of 3", "View 2 of 3, turned 120°", "View 3 of 3, turned 240°".

## Images

Every photo is a PNG with a transparent background, and each is listed once (umina-achala-chain#42, 2026-11-19):

- **`main_image`:** the main photo. It becomes `image`, which wallets and marketplaces show, on their own theme.
- **`images`:** the other angles, never the main photo again. At most 20 (umina-achala-chain#35).
- **On a background:** only a piece photographed on purpose on a background (none this round) goes in as a JPEG.
- **Size:** 2000–3000 px on the long side; at least 1000 px.
- **Not accepted by the mint:** HEIC, GIF, TIFF. Convert phone HEIC photos to JPEG first. WebP is accepted but gains little.
- Keep camera originals unedited and edit copies.

What the mint does with a photo (up to 25 MB): it strips EXIF/GPS and pins **one file** per photo, at most 1600 px on the long side. A photo with transparency becomes a PNG with a reduced palette (slightly lossy, about a quarter of a lossless PNG); one without becomes a JPEG at quality 82. No thumbnails are needed here.

For each stone: cut it out and export the transparent PNG. The `<name>1.jpg` files on white were the old main photos, from before umina-achala-chain#42; the posts no longer use them.
- A group photo: cut each stone out with the SAM 2 tool (`~/projects/sam2_goatstone`, `cut.py`), then clean the edge in GIMP (Layer → Transparency → Alpha to Selection, Select → Shrink/Grow) and export. The group photo stays as a layer in `<stone_type>_master.xcf`.

## Sources and rights

All images are from [Unsplash](https://unsplash.com), under the [Unsplash License](https://unsplash.com/license): free to use, commercial use included, with no attribution required; the photos may not be sold as they are or used to build a competing image service. An image from any other source (own photo, other stock, AI-generated) must say so here before it is added.

**Estimated views (agate A):** `agate_a2.png`–`agate_a6.png` and `agate_a_3d-model.glb` are not photos. They were generated from the Unsplash photo `agate_a1` with the SAM 2 tool (`~/projects/sam2_goatstone`): the stone is modelled as a rounded tumbled shape, and its sides and back are invented from the front. They are here to test the multi-image card and the 3D view (umina-achala/umina-achala-web#119); real stones get real photos and 3D scans.

**Mislabelled on purpose (agate A):** the Unsplash photo `agate_a1` was sold as agate, but the stone looks like a stromatolite (a fossil). It is kept as agate on testnet, as the example of why a third-party identification matters (umina-achala/umina-achala-chain#38): a post's own `stone_type` is only the seller's word. It must not be used for a real stone.

**Estimated 3D model (quartz B):** `quartz_b_3d-model.glb` is a step-cut gem built from the outline of the Unsplash photo `quartz_b1` (`gem_glb.py`): the top is the photo, the underside and the proportions are invented.

**Retouched (amethyst C–E):** `amethyst_c1`–`amethyst_e1` are the three beads cut from the earrings photo `achala_b1`, each fitted to a round outline; the small parts hidden by the gold fittings, and the gold reflected on the beads, were filled in from the bead's own colour.

**3D render (gold A):** `gold_a1` is cut from a 3D render on Unsplash (`mohamed-nohassi-Ff55WA-hcmQ`), not a photo of a real nugget. A real nugget photo should replace it before any client use. `gold_a_3d-model.glb` is a metallic 3D model built from that image (`stone_glb.py --metallic 1`).

**Estimated views (chrysocolla D):** `chrysocolla_d2.png`–`chrysocolla_d6.png` and `chrysocolla_d_3d-model.glb` are generated from the photo `chrysocolla_d1`, like agate A: the sides and back are invented.

**Fossil (ammonite A), never minted:** `ammonite_a.json` is the refusal test of the run: the stone list marks `ammonite` as a fossil, so the mint must refuse it (Ley 31204). It has no documents, because it is never pinned.

**Stones in an Achala are not minted alone:** a stone in a piece of jewelry exists only in its Achala's record, never also as an Umiña token. The stand-alone posts of the stones the Achalas carry (`amethyst_c` to `amethyst_e`, `quartz_c` and `quartz_d`) are kept for their photos and documents, but are not minted. Achala F is the same ring as Achala C (same photo, same quartz), so its post `achala_f` is kept but not minted.

**Not jewelry, minted as Umiña:** Achala A (a chrysocolla pendant whose photo shows only the stone) and Achala E and G (a gold nugget drilled for a cord, with no mounting) read as stones, not jewelry. Their posts `achala_a`, `achala_e` and `achala_g` are kept but not minted; `chrysocolla_a` and `gold_a` are minted as Umiña instead.

The PDFs are made up for testing. Their permit, REINFO and RUC numbers are not real.

## Storage

Plain git while the repo is small (about 15 MB now). Move `.xcf` files and originals to Git LFS if they grow past a few hundred MB.
