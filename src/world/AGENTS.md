# world module

Port of the `net.minecraft.world.item` payload types and enums the component
subset needs: `Rarity`, `DyeColor` (16 variants), `SwingAnimationType` in
`item/`; `SwingAnimation`, `CustomModelData`, `TooltipDisplay`, `UseCooldown`,
`Weapon`, `DyedItemColor`, `OminousBottleAmplifier`, `MapPostProcessing` in
`item/component/`; and `MapId` in `level/saveddata/maps/` (26.4 made it a
bare int record). Tests run standalone in `item/component/payload_tests.blood`.

The block-state foundation lives in `block/state/`: `property.blood`
(`BooleanProperty`/`IntegerProperty`/`EnumProperty` as one `Property` enum),
`state_definition.blood` (`StateDefinition` + builder), and
`block_behaviour_properties.blood` (scalar half of `BlockBehaviour.Properties`);
`level/material/push_reaction.blood` holds `PushReaction`. The component-driven
core of `Item` is in `item/item.blood`. Tests: `block/block_state_tests.blood`
and `item/item_core_tests.blood`.

## Rules

- **Java fidelity is the contract.** Check `decompiled/net/minecraft/world/item/`
  before changing behavior.
- Block-state layer: a `Property` value is addressed by its internal index (the
  integer Minecraft packs into state ids); `EnumProperty` keeps only the
  serialized value names. `StateDefinition` states are the cartesian product of
  the properties sorted by name (first varies slowest), with local ids computed
  from strides instead of materialized `StateHolder`s; builder validation
  failures are typed `StateDefinitionError` values.
- `BlockBehaviourProperties` keeps Java's defaults; fluent Java setters become
  in-place `mut` functions (`mut p` at the call site). `mapColor`, sounds, light
  and spawn predicates, required features, offset/instrument and rotation stay
  deferred with the types they need.
- `Item` carries its `DataComponentMap` directly (no registry-bound holder) and
  `ItemProperties` accumulates the component patches a Java constructor would
  have produced (`stacks_to`, `durability`, `rarity`, then `build`). Behaviour
  hooks, `COMMON_ITEM_COMPONENTS` and payload components are deferred with
  their layers.
- StringRepresentable enums (Rarity, DyeColor, SwingAnimationType) store their
  serialized name in the NBT form (`Tag.String`) and go on the wire as a
  varint id (`ByteBufCodecs.enumCodec` semantics). `byName(name, default)`
  keeps no default parameter.
- ExtraCodecs validation lives in `from_tag`/decode: POSITIVE_FLOAT for
  UseCooldown seconds, NON_NEGATIVE_INT/FLOAT for Weapon and SwingAnimation
  duration, intRange(0, 4) for OminousBottleAmplifier. Plain-codec types
  (DyedItemColor via RGB_COLOR_CODEC, MapId via Codec.INT) validate nothing.
- Java's `type` record field is a Blood keyword slot: `SwingAnimation` names
  it `animation_type`.
- Java's `DEFAULT`/`EMPTY` constants become `default()`/`empty()` fns when
  they would call `Vec.new()`/`Map.new()` (consts cannot call fns).
- Deviations: `TooltipDisplay` stores hidden components as network ids
  (`Vec<u32>`) internally — the port's fn fields cannot capture the
  DataComponents table — but its NBT form resolves ids back to component-name
  strings (vanilla `byNameCodec` form) via a call back into
  `minecraft.core.component`, and the wire form writes varint ids as Java
  does; `DyedItemColor.applyDyes` is deferred with the texture-tint color
  tables; `MapPostProcessing` is transient in Java (no persistent codec) and
  its minimal Int tag form only fills the type's fn fields.
- ItemStack itself, and the item/block Component-payload types (Food, Tool,
  Equippable, ...), are deferred with the Codec framework.

## Chunk storage (`level/chunk/`)

`chunk_pos.blood` (`ChunkPos`), `data_layer.blood` (`DataLayer`),
`strategy.blood` (`Strategy`/`Configuration`), `palette.blood` (`Palette`) and
`paletted_container.blood` (`PalettedContainer`); `chunk_error.blood` holds the
`ChunkError` they share. Tests: `chunk_tests.blood` and
`paletted_container_tests.blood` (plus `src/util/bit_storage_tests.blood` for
the storage primitive).

- `ChunkPos` packs `(x, z)` into Java's long key (`x` low 32 bits), hashes with
  Java's constants (goldens pinned in `chunk_tests.blood`), and keeps the
  block/region helpers with SectionPos arithmetic inlined (`c >> 4` /
  `c << 4`). `isValid` waits for `ChunkPyramid.MAX_CHUNK_COORDINATE_VALUE`;
  codecs wait for the Codec framework.
- `Palette` is one struct tagged by `PaletteKind` (Single, Linear, HashMap,
  Global). `id_for` returns `PaletteId` (`Id` or `Resize { bits, value }`)
  instead of invoking Java's `PaletteResize` callback; the container answers
  `Resize` by rebuilding its data at the next configuration, re-encoding the
  old cells and retrying. `GlobalPalette` reads a `core.IdMapper<T>` passed
  in. Elements compare by `Eq` and the hash-map palette is a Vec scan, so
  palette identity is structural rather than Java reference identity.
- `Strategy`/`Configuration` keep Java's bit-count tables for block states,
  noise biomes and biomes; the container's resize path rebuilds data every
  time instead of reusing it when the configuration is unchanged (same
  observable state). `ThreadingDetector`, Codec, FriendlyByteBuf read/write
  and `LevelChunkSection` (needs `BlockState`/`FluidState`/biomes) stay
  deferred.
- Consumer-style Java APIs become returned Vecs (`get_all`, `count` ->
  `Vec<PaletteCount<T>>`, `for_each_in_palette`); `count`/`get_all` keep
  first-seen order instead of Java's hash order. `copy` is named `to_copy`.
