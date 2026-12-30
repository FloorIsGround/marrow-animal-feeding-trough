# Credits and provenance

Slexom created [Animal Feeding Trough](https://www.curseforge.com/minecraft/mc-mods/animal-feeding-trough). This unofficial adaptation targets the behavior of [Fabric 1.1.0+1.20.1, file 5305053](https://www.curseforge.com/minecraft/mc-mods/animal-feeding-trough/files/5305053). It has no affiliation with Slexom, Mojang, Microsoft or MarrowMC.

## Code

The Blood implementation and tests are licensed under the [MIT License](LICENSE). The implementation was written independently from public descriptions, declarative game data, observations of the running reference and the Marrow SDK. No upstream implementation code was used.

The two optional service protocol files were supplied by FloorIsGround under the same MIT license. The only change was replacing the namespace on the first line. The original SHA-256 digests are listed below. Neither the scheduler implementation nor the service provider is included.

```text
cbf8368ef7cabf890358bf124c755884773dc0c24b0063c9168896aa4d106018  wake_client.blood
79fd0e778e81321b41648cc6f28a59f4a4af75ca6dbd45d6e641b4077302df6a  wake_client_tests.blood
```

## Reference data

The pinned Fabric file identifies Slexom as author and declares `CC0-1.0` in `fabric.mod.json`. See the [author's pinned CC0 dedication](https://github.com/Slexom/animal-feeding-trough/blob/86392c70ade8a96ad5cab1aaa3dc9e8013f10a90/LICENSE) and [local copy](LICENSE-CC0). The CurseForge listing and Forge metadata instead say MIT. This project uses the specific Fabric materials identified here and makes no licensing claim about other distributions.

The blockstate, model and translation JSON below come from that Fabric archive. Only line endings and final newlines changed. The recipe and unlock use the same five wooden slabs and item ID in the target version's data formats. The original item model remains available as an alias. The new item definition points directly to the same block model. The runtime registers the self drop. Marrow supplies the native widgets. The running game supplies the textures, item renderers and font. The package contains no game or mod binaries, logo, fonts, texture pixels or GUI images. The release gallery shows the port in its own test world.

### SHA-256 of original inputs

```text
4c39afc711918fae23ea46cb5c71c08d08ccabcba88b4ce7aba9d614c4ed5146  Fabric 1.1.0+1.20.1 (CurseForge 5305053)
a2010f343487d3f7618affe54f789f5487602331c0a8d03f49e9a7c547cf0499  LICENSE at 86392c70ade8a96ad5cab1aaa3dc9e8013f10a90
e4578ef043f0418a2a699ee89bf17356fb763dcd8279b1b7253ac76cbfe57def  fabric.mod.json
b2246e487746f7d85ab89c798ab086c3509d0e56ad34865136b5564634e7c0db  data/animal_feeding_trough/recipes/feeding_trough.json
a9ea2ade507eff60e30a90a9b93575b341886cbd3c4d7c1f65535ba7da896b2f  data/animal_feeding_trough/advancements/recipes/decorations/feeding_trough.json
8d37a4b97fd14ea1638935358eec205761f17cae1f1ff13d635077595ac43f82  data/animal_feeding_trough/loot_tables/blocks/feeding_trough.json
2d707de32d50c85182e1a525898edcfd79d545ca87f5bf5f5071f5691a7a88b5  assets/animal_feeding_trough/blockstates/feeding_trough.json
9f8e2a9af8e2a20e0a76fbb2bd3930e5cf131ae5dedd134ac69b4f2994c12c6a  assets/animal_feeding_trough/lang/en_us.json
cfe0e4d9e0851c4dbd792718c9c9a2a44284a5253f143bfd3aff25724191b829  assets/animal_feeding_trough/lang/fi_fi.json
eec239c0fb6a649e126480d1bdd8a2894d7f360275269223bd78d527de18dd41  assets/animal_feeding_trough/lang/it_it.json
5ceac6531daa48f6790c867a48b4df49586f635d4a9bf102a94081155c97b55b  assets/animal_feeding_trough/lang/ru_ru.json
786c8e24640dd830adafafe5a8e1d424492edf845b58b714cbf37880be455823  assets/animal_feeding_trough/models/block/feeding_trough.json
5f7374ea923ee16bc782ea0718e57a557d2cabe70dd0c098e6b230d4438e53ce  assets/animal_feeding_trough/models/block/feeding_trough_content_1.json
6b25e4adc5bbe3a44739eb126afd228487f106ef13e2ff7477e4219fc655add5  assets/animal_feeding_trough/models/block/feeding_trough_content_2.json
a8ace9814711791ebe5ed6e2f96bbbbb40e93754b304c373e2432405f4638b26  assets/animal_feeding_trough/models/block/feeding_trough_content_3.json
be9a1a46d960fe83792c0d027492bcc5af6896fdc95f9b816a91533fd6eae87b  assets/animal_feeding_trough/models/block/feeding_trough_content_4.json
902cbbc98052d31d023aa8c98eca833a11324eaad040413a5cc00d2c84e1f9c8  assets/animal_feeding_trough/models/item/feeding_trough.json
```
