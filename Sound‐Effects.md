# Sound effects

Every trail sounds like its element, in two parts:

- **While the die flies:** a quiet loop that follows the die's speed, so a fast die roars, crackles or hums and the sound dies away as it slows: a fire roars and crackles, ice crackles and creaks, lightning charges the air with static, thunder rumbles, acid sizzles, poison bubbles like a cauldron, necrotic drones and moans, radiant shimmers, healing holds a choir's chord, a comet whooshes, the Bard's Song plays a tune, and so on.
- **When the die bounces:** the moment a die hits the table, a wall or another die, its trail bursts out loud: a flare-up of flame, ice breaking, a lightning strike, a thunder boom, a cauldron boiling over, a stone thud, a blade clang, a chime of bells, a splash, ... The harder the impact, the louder and deeper the hit, and the loop swells with it, so the bounces are what you hear most. The final landing counts as a (soft) bounce too.

## Choosing a sound

Every damage type and every design has its own sound theme: the Flame design sounds like fire damage, Frost like cold, Storm like lightning, Orbiting Stones like bludgeoning, Knives like slashing, Arcane Ward like temporary HP, ... Damage dice always keep their damage type's sound.

For your own trails you choose: every layer has a **Sound** picker in [The Dice Trails Window](The-Dice-Trails-Window) with:

- its design's own sound,
- *None*,
- or any of the **23 themes**, so a Blue Flame can crackle like ice or a layer made of your own image can roar like fire.

An image is silent unless you give it a sound. Picking one plays its bounce, and the speaker button plays it again. A trail with several layers plays all of their sounds, each as loud as its layer's opacity.

## Volume

The sounds play on Foundry's **Interface** audio channel, so that volume slider applies on top of the module's own **Sound volume** setting. You can switch them off with **Trail sounds** in [Settings](Settings).

The live preview in the Dice trails window is silent (it would loop forever while you design); **Test roll** plays the sound on the table.

## Where the sounds come from

All sounds are the module's own: `tools/make-sounds.py` synthesizes them from noise, sine waves, filters and envelopes, with no recordings or third-party samples, and they are dedicated to the public domain (CC0 1.0), see [sounds/LICENSE-CC0-generated.txt](https://github.com/dxcufgb/FoundryVTT-dice-trails/blob/main/sounds/LICENSE-CC0-generated.txt). More in [Credits](Credits).
