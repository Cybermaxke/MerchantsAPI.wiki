### Description

The merchants api is a expansion of the bukkit api to be able to create custom merchants without any need of an attached entity and being able to modify it.

### Download?
You can find the builds for the api and all the implementation versions are in this [dropbox](https://www.dropbox.com/sh/3fk9117ja3m2lgj/AAA-Coe9653KoUpy1VQZpn3aa?dl=0).
#### Which download do I chose?
It depends on the minecraft version, for the older minor versions is only a implementation for the last build of that release, newer versions will support every build.

Example:

|   Minecraft version  | Version name | Note |
|----------------------|--------------|------|
| 1.8    | v1800 ||
| 1.7.10 | v1710 ||
| 1.7.9  | v1709 | Not available |
| 1.3.2  | v1320 ||

#### There are only builds for spigot and I am using craftbukkit?
The implementations are build against spigot builds, but they should work for craftbukkit, if there are any issued, just open a ticket on the issue tracker of github.

### How to use it?
```java
// Access the merchants api
MerchantAPI api = Merchants.get();
// Create a new merchant
Merchant merchant = api.newMerchant("My Name");
// Add some offers
// Arg: 1=result; 2=first offer item; 3=(optional)second offer item
merchant.addOffer(api.newOffer(new ItemStack(Material.EMERALD, 10), new ItemStack(Material.DIAMOND, 3));
merchant.addOffer(api.newOffer(new ItemStack(Material.EMERALD, 30), new ItemStack(Material.DIAMOND, 3), new ItemStack(Material.STONE, 64));
// Open the inventory for a player
Player player = ...; // Access by any way
merchant.addCustomer(player);
```

### How can I use the merchant trade listener?
```java
Merchant merchant = ...; // Access by any way
merchant.addListener(new MerchantTradeListener() {

	@Override
	public void onTrade(Merchant merchant, MerchantOffer offer, Player customer) {
		// Do stuff
	}

});
```