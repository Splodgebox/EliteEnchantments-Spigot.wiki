# Creating Enchantments
Creating enchantments is really simple to do and you can customize each enchantment you create to follow the idea you have.

```yaml
  headless: [Enchantment Name (Lowercase)]
    name: "Headless" [Enchantment Displayname]
    description: [Enchantment Description]
      - 'Victims have a chance of'
      - 'dropping their head on death.'
    group: "SIMPLE" [Enchantment Group]
    applies: "SWORD" [Enchantment Application Group]
    type: "KILL" [Enchantment Type]
    levels: 
      1: [Level Number]
        chance: 2.5 [Enchantment Chance] (OPTIONAL)
        cooldown: 5 [Enchantment Cooldown] (OPTIONAL)
        condition: "isHolding BOW" (OPTIONAL)
        sound: "ENTITY_BAT_DEATH:5" [Enchantment Sound] (OPTIONAL)
        particle: "FLAME" [Enchantment Particle] (OPTIONAL)
        effects:
          - 'DROP_HEAD' [Enchantment Effect]
```
**Enchantment Name (Lowercase)** - This is the id you will use to fetch the enchantment via command and how the plugin will fetch the enchantment backend.

**Enchantment Displayname** - This is the name that will be used on enchantments item and when the enchantment is applied to the item

**Enchantment Description** - This will be the text used on the enchantment item 

**Enchantment Group** - This will be the enchantment group, this can control the color, position and activation depending on values you set in the groups.yml [Check out the section about groups]()

**Enchantment Applies** - This will be the items this enchantment can be applied to, this can be overrided if a user with permission applies the enchantment with a command.

**Enchantment Type** - This will be the trigger event, meaning when this event happens the enchantment will be activated if all conditions are met