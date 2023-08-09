To block a craft is very simple, just edit the `config.yml` file and in the `blocked-crafts` section add the ID of the item.
Example:
``` ruby
blocked-crafts:
  - DIAMOND_SWORD
  - GOLDEN_APPLE
  - ANVIL
  - WOODEN_AXE
```
To block the crafting of the wooden sword, it would look like this
``` ruby
blocked-crafts:
  - DIAMOND_SWORD
  - GOLDEN_APPLE
  - ANVIL
  - WOODEN_AXE
  - WOODE_SWORD
```