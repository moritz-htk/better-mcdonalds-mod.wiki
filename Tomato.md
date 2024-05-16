![tomato](https://i.imgur.com/y3d1jg7.png)

| Feature                                                  |                                                                         |
|----------------------------------------------------------|-------------------------------------------------------------------------|
| [Rarity](https://minecraft.wiki/w/Rarity)                | Common                                                                  |
| [Renewable](https://minecraft.wiki/w/Renewable_resource) | Yes                                                                     |
| Stackable                                                | Yes (64)                                                                |
| [Restores](https://minecraft.wiki/w/Food)                | 1 (![](https://minecraft.wiki/images/Half_Hunger_%28icon%29.png)) |
| ID                                                       | better_mcdonalds_mod:tomato                                             |

A **tomato** is a [food](https://minecraft.wiki/w/Food) [item](https://minecraft.wiki/w/Item) obtained from tomato crops that can be used for farming and crafting.

**Tomato crops** are planted in [farmland](https://minecraft.wiki/w/Farmland) and used to grow tomatoes.

## Obtaining

### Farming
When a fully-grown tomato crop is harvested, it drops 1 tomato and 1 to 4 [tomato seeds](https://github.com/moritz-htk/better-mcdonalds-mod/wiki/Tomato_Seeds). A tomato crop has a total of four stages (0-3) from the time it is planted until it can be harvested. If a crop is harvested before it is fully grown, it just drops one seed.

### Chest loot
<table>
<thead>
  <tr>
    <th>Item</th>
    <th>Structure</th>
    <th>Container</th>
    <th>Quantity</th>
    <th>Chance</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="3">Tomato</td>
    <td><a href="https://minecraft.wiki/w/Pillager_Outpost">Pillager Outpost</a></td>
    <td>Chest</td>
    <td>1–3</td>
    <td>58%</td>
  </tr>
  <tr>
    <td><a href="https://minecraft.wiki/w/Shipwreck">Shipwreck</a></td>
    <td>Supply chest</td>
    <td>1-4</td>
    <td>42%</td>
  </tr>
  <tr>
    <td><a href="https://minecraft.wiki/w/Village">Village</a></td>
    <td>Savanna house chest</td>
    <td>1-7</td>
    <td>72%</td>
  </tr>
</tbody>
</table>

## Usage

### Food
Eating a tomato restores 1 (![](https://minecraft.wiki/images/Half_Hunger_%28icon%29.png)) hunger and 0.3 [saturation](https://minecraft.wiki/w/Hunger#Mechanics).

### Composting
Placing a tomato into a [composter](https://minecraft.wiki/w/Composter) has a 65% chance of raising the compost level by 1.

### Crafting ingredient
Tomato is used as an ingredient in some recipes.

<table>
<thead>
  <tr>
    <th>Name</th>
    <th>Ingredients</th>
    <th><a href="https://minecraft.wiki/w/Crafting">Crafting</a> recipe</th>
  </tr>
</thead>
<tbody>
    <tr>
        <td><a href="https://github.com/moritz-htk/better-mcdonalds-mod/wiki/Tomato_Seeds">Tomato Seeds</a></td>
        <td><b>Tomato</b></td>
        <td><img src="https://i.imgur.com/ZSZ3NPQ.png"></td>
    </tr>
    <tr>
        <td><a href="https://github.com/moritz-htk/better-mcdonalds-mod/wiki/Ketchup">Ketchup</a></td>
        <td><a href="https://minecraft.wiki/w/Water_Bucket">Water Bucket</a> + <a href="https://minecraft.wiki/w/Sugar">Sugar</a> + <a href="https://github.com/moritz-htk/better-mcdonalds-mod/wiki/Salt">Salt</a> + <b>Tomato</b></td>
        <td><img src="https://i.imgur.com/HA5OR0R.png"></td>
    </tr>
    <tr>
        <td><a href="https://github.com/moritz-htk/better-mcdonalds-mod/wiki/Snack_Salad">Snack Salad</a></td>
        <td><b>Tomato</b> + <a href="https://github.com/moritz-htk/better-mcdonalds-mod/wiki/Lettuce">Lettuce</a> + <a href="https://minecraft.wiki/w/Carrot">Carrot</a></td>
        <td><img src="https://i.imgur.com/mhbN5oj.png"></td>
    </tr>
</tbody>
</table>

## Data values

### ID
| Name        | [Identifier](https://minecraft.wiki/w/Resource_location) | Form  | [Block tags](https://minecraft.wiki/w/Tag) | Translation key                          |
|-------------|----------------------------------------------------------|-------|-------------------------------------------|------------------------------------------|
| Tomato Crop | `tomato_crop`                                            | Block | `bee_growables` `crops`                   | `block.better_mcdonalds_mod.tomato_crop` |
| Tomato      | `tomato`                                                 | Item  | -                                         | `item.better_mcdonalds_mod.tomato`       |

### Block states
<table>
<thead>
  <tr>
    <th><a href="https://minecraft.wiki/w/Block_states">Name</a></th>
    <th>Default value</th>
    <th>Allowed values</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="4">age</td>
    <td rowspan="4"><code>0</code></td>
    <td><code>0</code></td>
  </tr>
  <tr>
    <td><code>1</code></td>
  </tr>
  <tr>
    <td><code>2</code></td>
  </tr>
  <tr>
    <td><code>3</code></td>
  </tr>
</tbody>
</table>