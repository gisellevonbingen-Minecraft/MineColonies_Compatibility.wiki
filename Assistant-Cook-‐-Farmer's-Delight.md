# Overview

Assistant Cook(Chef) can craft items using Farmers' Delight's Cooking/Cutting recipes.<br>
Need a 'Knife' tool and Cutting Board in building for Cutting Recipe.<br>
In Cooking Recipe, need to place heated Cooking Pot.

# Teach Recipe

You can teach crafting recipes in each menu.<br>

1. Cutting Recipes with Knife<br>
<img width="465" height="501" alt="image" src="https://github.com/user-attachments/assets/ba2f0461-cca9-41a3-be32-ae62731ac66c" />

2. Cooking Recipes with Cooking Pot<br>
<img width="465" height="501" alt="image" src="https://github.com/user-attachments/assets/14610f25-cd39-4dec-be49-b63b1f72e939" />

3. Feast Plating Recipes<br>
<img width="465" height="501" alt="image" src="https://github.com/user-attachments/assets/5d6dfc10-3615-4253-8502-b191815ad92c" />

# Crafting

## 1. Cutting Recipes

Need to place Cutting Board in building.<br>
The output items are follows chance as is from original Recipe.

## 2. Cooking Recipes

Need to place heat source under the Cooking Pot in building.<br>
Reference ['#farmersdelight:heat_sources'](https://github.com/vectorwing/FarmersDelight/blob/1.20/src/generated/resources/data/farmersdelight/tags/blocks/heat_sources.json) tag please.

![image](https://github.com/user-attachments/assets/f863d77b-ebf0-4e08-8cd1-700cc920fabf)

## 3. Feast Plating Recipes

Feast Block will be split into each plated items.<br>
The blocks extended from [`FeastBlock.class`](https://github.com/vectorwing/FarmersDelight/blob/1.21/src/main/java/vectorwing/farmersdelight/common/block/FeastBlock.java) are supported automatically.


<img width="692" height="586" alt="image" src="https://github.com/user-attachments/assets/cc3427dc-545c-4118-a366-ee5cce5aabe4" />
