# Oxygen: Shop Configuration

General configuration information: [link](https://github.com/AustereTony-MCMods/Oxygen-Core/wiki/Configuration)

File structure:

![](https://github.com/AustereTony-MCMods/Oxygen-Shop/blob/info/wiki/images/config_structure.png)

Parameters:
  Client
  - "enable_shop_menu_key" [boolean] - enable the "open shop menu" key

  - "shop_menu_key" [int] - the key code for the "open shop menu" key

     Used to set the default key value in the control menu and in the Oxygen Menu. Keycodes are available here: https://minecraft.gamepedia.com/Key_codes

  Server
  - "shop_currency_index" [int] (synchronized) - the index of the virtual currency used by the shop

  - "shop_cart_size" [int] (synchronized) - the size of the shopping cart

    The number of different items that can be purchased per one operation.
  - "shop_menu_operations_timeout_millis" - [int] - timeout of operations in the shop menu in milliseconds

    The timeout is used to prevent unauthorized buying and selling operations (in case of modification of the client by intruders). The timeout is reset when the menu is opened using the command and comes after the time specified by this value. For operators timeout
    disabled.

   - "enable_shop_access" [boolean] (synchronized) - defines default access to the shop for all players

   - "enable_trade_menu_access_clientside" - [boolean] (synchronized) - allow the client to open the trading menu

    The value of this parameter determines the access rules in the trade menu. If "true", then the player will be able to open the menu in the usual way and make any operations. If "false", then opening the menu for the player will be possible only with chat command and the timeout for operations will be used.

  - "enable_shop_management" [boolean] - permission to edit shop offers during the game

  - "shop_item_receiving_mode" [int] - defines the method of getting purchased items

     The value "0" - sending items to mail, "1" - adding to inventory.

  - "advanced_logging" [boolean] - advanced operations logging 

     If active, every purchase operation in the shop will be logged.