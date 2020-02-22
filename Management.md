# Shop Management

Adding and deleting offers is possible using chat commands (available only to operators) or manually. The data is stored in the JSON file "shop_offer.json" in the folder ".minecraft/config/oxygen/data/server/shop/". To commands, the privilege "shop:shopManagement" [id - 1501, type - BOOLEAN] is required (the role "Operator (100)" has this privilege by default).

Commands for adding and deleting offers can be performed only by players. To save changes use the command "/oxygenop shop -save-offers". If JSON file was edited manually, changes can be applied with the command "/oxygenop shop -reload-offers".

### Offer Creation 

"/oxygenop shop -create-offer {amount} {price} {discount}"

To create an offer, you need to take the item in the main hand and use the command, indicating:
 - "amount" - the number of items per offer
 - "price" - total price
 - "discount" - a percentage discount (not taken into account when calculating the price, used only for display in the menu - discount must be included in price)

### Remove Offer

"/oxygenop shop -remove-offer"

To delete an offer, you need to take the item in main hand and enter the command. All offers with this item will be deleted.
