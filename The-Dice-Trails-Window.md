# The Dice Trails window

The window where you design trails for every roll that is not damage. Open it from the **d20 button in the Token Controls**, or from **Configure Settings → Dxcufgb's dice trails → Open the Dice trails window**. It works like a paint box.

With a token selected that you own (the GM owns them all) it opens on that character's trails; otherwise on your own.

## Designs and styles

There are **76 designs, each with several styles**. Pick a category from the dropdown (Elements, Damage Types, Magic, Light & Stars, "Nature, Stone & Steel", Classes, Species, Backgrounds, or an image of your own), then click one of the buttons for the designs in it.

15 are the [damage type trails](Damage-Type-Trails) (category *Damage Types*), 13 are made for the D&D classes, 12 for the D&D species and 16 for the D&D backgrounds; their styles include subclass, lineage and ancestry names (Battle Smith, Eldritch Knight, Wood Elf, Storm Giant, ...). An image of your own is described [below](The-Dice-Trails-Window#your-own-image-as-a-layer).

Every design and all of its styles are listed in [Designs and Styles](Designs-and-Styles).

## Layers

**Layers: combine effects into one trail.** Stack up to **20 layers** into one trail, for example Blue Flame + Spectral Knives + Stardust. Each layer has its own design, style, fine-tuning and effects. Reorder, duplicate or remove them.

- **Fine-tune every layer:** width, length, speed, opacity, number of particles, and an own colour instead of the style's.
- **Effects for every layer:** *Glow* (an aura around the die), *Pulse* (a beat along the streak and aura), *Sparkle* (glints) and *Wave* (a weaving motion).
- **Sound**: each layer has a sound picker; see [Sound Effects](Sound-Effects).

Every layer is drawn in full on every die, so a trail with many busy layers costs frames on slower computers: lower the **Trail intensity** setting in [Settings](Settings) or the layers' *Particles* if rolls stutter.

## Your own image as a layer

**Your own image as a layer.** Pick *Your image*, then **Browse** to an image or **Upload** one (PNG, WebP or any other image). Uploads go to `worlds/<your world>/dxcufgbs-dice-trails/`. Choose how it moves (trailing behind the die, circling, rising, bursting out, fluttering down, spinning on the die), its size and how many, and its colour: *Original colours*, *Tint* or *Recolour*, optionally glowing like light (additive blending).

Uploading needs Foundry's *Upload New Files* permission. Without it you can still pick an image that is already on the server, or type its path or URL.

## Live preview

**Live preview:** a die flies through the window with the trail, rests a moment and goes again. Every change shows at once. **Test roll** throws a d20 on the table with the trail and its sound.

## Kinds of roll

**Give it to your rolls:** tick the kinds of roll and click **Use for ticked rolls**. Each kind can have a different trail:

| Kind | Rolls |
| --- | --- |
| Attack rolls | weapon and spell attacks |
| Checks | ability, skill and tool checks |
| Saving throws | saving throws and concentration |
| Death saves | death saving throws |
| Initiative | initiative rolls |
| Other rolls | everything else that is not damage or healing: hit dice, plain `/roll` commands, tables, ... |

The kind is read from the dnd5e and pf2e roll flags; in other systems rolls are *Other rolls* unless they are initiative. Damage and healing dice always keep their damage type trail.

## Trails for characters

**A trail for every character.** **Trails for**, at the top of the window, picks whose trails you are editing: your own, or a character or token you own (the GM owns them all). Select a token and open the window to edit that token's trails; its current trail is loaded.

- A roll made as a character uses that character's trail for that kind of roll, and its player's own trail for any kind it has none for.
- A linked character's trails are shared by all its tokens. An unlinked token (a monster, say) keeps its own, so every goblin can look different.

### Default trails

**A default trail for every character.** Every character starts with a trail on all its rolls that are not damage (attacks, checks, saves, death saves, initiative and other rolls), made of three layers: its class design, its species design and its background design.

- Each picks the style named after its subclass or lineage when there is one (a Berserker gets *Blood Rage: Berserker*, a Wood Elf *Elven Grace: Wood Elf*), otherwise the design's first style.
- Older backgrounds use the closest design (Folk Hero → Harvest, Outlander → Pathfinder, Urchin → Back Alley, ...).
- A creature without a class (a monster or NPC) gets the design of its creature type instead, styled after its name where one fits: an *Adult Blue Dragon* gets *Dragon Breath: Blue*, a *Frost Giant* *Titan Stride: Frost Giant*, undead get *Necrotic*, fiends *Infernal Legacy*, ...
- A character nothing is known about gets a silver *Comet*, so every character and token has a trail.

The default trail is saved on the character (an unlinked token's on that token) just like a trail its player gave it, so it shows in the Dice trails window and can be changed or taken off there. Until it has been saved, rolls and the window use it anyway. The active GM writes the defaults (without a GM, the character's player does).

Kinds of roll the player already gave a trail keep theirs. When the class, species or background changes, the kinds still using the old default get the new one; a kind whose trail was taken off stays off.

The GM can switch this off with the world setting **Default trails from class, species and background**.

## Everyone sees them

**Everyone sees them.** Your own trails belong to your user, so they follow you to any computer; characters keep theirs in the world. Everyone sees the trails on the rolls they belong to. Each player can turn other players' trails off for themselves with **Show other players' trails** in [Settings](Settings).

## Saving, sharing and moving trails

- **Saved trails:** save the whole stack under a name and load it again later.
- **Export / import:** **Export to file** saves the trail in the editor as a single `.dice-trail.json` file, with every image of your own packed inside it.
- **Import from file** in any other world or Foundry adds those images to that world (in `worlds/<world>/dxcufgbs-dice-trails/imported/`, each image only once), loads the trail into the editor and adds it to your saved trails. Importing images needs permission to upload files; otherwise ask the GM to import it.
- PNG, WebP, JPEG, GIF and AVIF images are packed; SVG images and web addresses that don't allow it are kept as links only.

The file format is described on the [API](API#exported-files) page.
