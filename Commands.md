# Oxygen: Trade Commands

Module commands are registered as arguments to the Core commands: "/oxygenc", "/oxygens" and "/oxygenop".

### Server - Operators

**Open the shop menu:** "/oxygenop shop -open-menu {target}"

_Available for: console, player_

As the target can be used the username or selector (only players, except @a).

**Reload shop offers:** "/oxygenop shop -reload-offers"

_Available for: console, player_

Offers are stored in a JSON file in the folder ".minecraft/config/oxygen/data/server/shop/". The command can be used in case of manual editing of a file to apply changes.

**Save changes:** "/oxygenop shop -save-offers"

_Available for: console, player_

The command must be used in case of editing shop offers using commands.

**Create offer:** "/oxygenop shop -create-offer {amount} {price} {discount}"

_Available for: player_

To create an offer, you need to take the item in the main hand and use the command, indicating:
  - "amount" - the number of items per offer
  - "price" - total price
  - "discount" - a percentage discount (not taken into account when calculating the price, used only for display in the menu - discount must be included in price)

**Remove offer:** "/oxygenop shop -remove-offer"

_Available for: player_

To delete an offer, you need to take the item in main hand and enter the command. All offers with this item will be deleted.

### Client
 
**Open shop menu:** "/oxygenc shop"

**Delete cached shop data:** "/oxygenc shop -reset-data"

Data will be reloaded when you open the menu.
