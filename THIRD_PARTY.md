# Third-party components

The original project licence remains in `LICENSE`.

LVGL 9.2.2 is vendored under `sim/lvgl/` because it was absent from the
authoritative ZIP. The annotated tag object is
`c98ab243621a2a948674da5339c15da88832f928`; it resolves to commit
`7f07a129e8d77f4984fff8e623fd5be18ff42e74`. Its MIT licence is retained as
`sim/lvgl/LICENCE.txt`.

SDL2 is linked from Raspberry Pi OS (`libsdl2-dev`) and is not redistributed
in this source package. The build script records the installed version.

## M9 gameplay integration

Selected changes and first-sale/tool-lock icon assets from mediacutlet/pocket-tank v0.3.5, commit f827ba8194b082a87cff71655d08ac36a185e06f (MIT; project LICENSE retained). Source baseline c579605. New angelfish store silhouette is original project art. Model/tokenizer are unchanged.

## M10 backgrounds

Original project pixel drawings and procedural effects, under the project MIT licence. See assets/backgrounds/PROVENANCE.md; no handoff screenshot pixels are used. Pillow is an optional art-generation dependency only.

## M11.5 backdrop themes

The theme geometry and palettes in `common/upstream_backdrops.inc`,
`common/upstream_backdrops.h` and `common/upstream_backdrop_shapes.inc`
are adapted from MediaCutlet/Pocket Tank v0.4.2, commit
`c0d37ae8812c53872b066b07c6a2d74b3a218ea9`, under
PolyForm Noncommercial 1.0.0. See
`assets/licenses/Pocket-Tank-v0.4.2-NOTICE.txt` and
`assets/licenses/Pocket-Tank-v0.4.2-PolyForm-Noncommercial.txt` for the
required notices and licence. The original MIT licence above remains in
effect for the earlier components that were distributed under it.
