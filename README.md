# Star Trails Breeze remote config (switch-off file)

`config.json` is the file the app reads at launch from `BreezeConfig.remoteConfigUrl`
(https://raw.githubusercontent.com/JycosDev/startrailsbreeze-config/main/config.json), cached on the device; the app
works without it. Same arrangement as `JycosDev/adventurebreeze-config`. The kit's `RemoteConfig.cs` reads `features[]`.

- `features[].id` is a product id. `enabled: false` makes its Store row read `notice` (default "Temporarily
  unavailable") with the button disabled, so nobody can buy while a problem is open. Owners keep what they bought.
  A game with no product yet has an empty list.
- `message` is shown once on the home screen when non-empty.
- raw.githubusercontent caches for about five minutes; devices pick a change up on their next launch.

Nothing here affects prices, and the request carries nothing about the player or the device.
