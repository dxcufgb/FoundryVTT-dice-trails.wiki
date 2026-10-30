# Troubleshooting

**No trails at all.**
The module requires **Dice So Nice** 5. Check that it is active, and that **Show dice trails** is on in [Settings](Settings).

**Rolls stutter or the frame rate drops.**
Every layer is drawn in full on every die. Lower **Trail intensity** in [Settings](Settings), or lower the *Particles* of busy layers in [The Dice Trails Window](The-Dice-Trails-Window).

**My attack rolls use the "Other rolls" trail.**
The kind of roll is read from the dnd5e and pf2e roll flags. In other systems every roll except initiative counts as *Other rolls*.

**I can't upload an image for a layer.**
Uploading needs Foundry's *Upload New Files* permission. Without it you can still pick an image that is already on the server, or type its path or URL.

**A player can't import a trail with images.**
Importing images needs permission to upload files; otherwise ask the GM to import it.

**An image in an exported trail is only a link.**
PNG, WebP, JPEG, GIF and AVIF images are packed; SVG images and web addresses that don't allow it are kept as links only.

**I don't see other players' trails.**
Turn on **Show other players' trails** in [Settings](Settings).

**No sound.**
Check **Trail sounds** and **Sound volume** in [Settings](Settings) and Foundry's **Interface** volume. A layer made of your own image is silent unless you give it a sound with its **Sound** picker. The live preview in the window is always silent; use **Test roll**.

Still stuck? [Open an issue](https://github.com/dxcufgb/FoundryVTT-dice-trails/issues).
