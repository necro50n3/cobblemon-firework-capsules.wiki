# Creating a Sticker
Refer to the [example](https://github.com/necro50n3/cobblemon-firework-capsules/tree/main/example/example_sticker) for a basic layout on creating a simple sticker and example files for each component.

## The Sticker Item
All stickers are a sub-type of the `fireworkcapsules:sticker` item, with a `fireworkcapsules:sticker_explosion` data component. The data component follows either the basic or complex structures:
<details>
<summary>Simple Codec</summary>
<code>Required fields: `id`</code>
<pre><code>{
    "id": "fireworkcapsules:thunder_sticker",
    "color": 16769024,
    "sound": "cobblemon:move.thunder.target",
    "type": "BEDROCK"
}
</code></pre>
</details>
<details>
<summary>Complex Codec</summary>
<code>Required fields: `id`, `colors`</code>
<pre><code>{
    "id": "fireworkcapsules:thunder_sticker",
    "colors": [ 16769024 ],
    "fadeColors": [],
    "hasTrail": false,
    "hasTwinkle": false,
    "sound": "cobblemon:move.thunder.target",
    "type": "CUSTOM"
}
</code></pre>
</details>

To create all the components for a sticker you will need a particle file, model file, and texture files all with the same name as the sticker's id. For example, a sticker with the id `fireworkcapsules:example_sticker` requires the following files:
```
└── assets/fireworkcapsules/
    ├── bedrock/particles/
    │   └── example_sticker.particle.json            // particle file
    ├── models/item/stickers/
    │   └── example_sticker.json                     // item model
    └── textures/
        ├── item/stickers/
        │   └── example_sticker.png                  // item texture
        └── particle/
            └── example_sticker.png                  // particle texture. Only required if the particle file uses a custom texture
```

**IMPORTANT**: The model and texture files MUST be under the `fireworkcapsules` namespace.

When creating the particle, note that the identifier should match the same id, while the texture should be `fireworkcapsules:textures/particles/example_sticker` (note the plural).

In the language file make sure you also have the following keys.
```
{
    "item.fireworkcapsules.example_sticker": "Example Sticker",
    "item.fireworkcapsules.sticker.id.example_sticker": "Example"
}
```

While a resource pack is all that is needed when creating a sticker, you can implement a data pack for some small extra features.
```
└── data/fireworkcapsules/
    ├── recipe/
    │   └── example_sticker.json                     // sticker recipe
    └── sticker/explosion/
        └── example_sticker.json                     // Adds the sticker to the creative tab and XEI tabs. Follows the codec format above
```

## Custom Sticker Types
By default, stickers use the `BEDROCK` sticker type, which utilises Cobblemon's snowstorm particle system. There are two other types which can also be defined. The `FIREWORK` sticker type, however, is only used internally for Minecraft fireworks and should not be used in an addon.

The `CUSTOM` sticker type will require a custom mod to register a `CustomParticleFunction` consumer. This must be registered on the client side.
```
CapsuleParticle.register(ResourceLocation id, CustomParticleFunction function)

@FunctionalInterface
public interface CustomParticleFunction {
    void create(ClientLevel level, double x, double y, double z, int entityId, ParticleEngine engine, StickerExplosion sticker, float scale);
}
```