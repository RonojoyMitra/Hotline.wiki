This is Luke's page, I'll be talking about the weapon system.
Basically all weapons have three basic actions; you can use, throw, or pickup.
The weapons inherit from a parent WeaponClass script. That's where the Use, Throw, and Pickup functions are stored.
When a weapon is "pickedup" by the player, its parent is set to the player and the player stores a reference to that specific weapon object. That's how the player is able to access the Use and Throw functions. Then from there, you get blasting or get dying.