### Description

The merchants api is a expansion of the bukkit api to be able to create custom merchants without any need of an attached entity and being able to modify it.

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