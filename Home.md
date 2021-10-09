### Sky Co-op API

Sky Co-op API this is part of Sky Co-op mod that allow other mods send and receive data packets over the multiplayer.

### Beginning
Add SkyCoop.dll to your references in your Visual Studio project. Everything is done! Everything that you need you can call with using SkyCoop.API class.

### Values  & Mehods
## `SkyCoop.API.m_ClientState` 
This is variable of type `SkyCoopClientState`, this equal `SkyCoopClientState.HOST` if you are host, `SkyCoopClientState.CLIENT` if you client that connected to server, and `SkyCoopClientState.NONE` if you not on server and not hosting anything.

## `SkyCoop.API.m_MyClientID `
This is variable of type `int`, contains your ID on the server (Host's always has ID 0). But make sure! ID isn't recalculating if someone has leave! This means if on server was players with ID 1, 2, 3, and then suddenly player with ID 2 has leave, player with ID 3 still will have ID 3, and new connected player will be ID 2 but not 4!

### Usage!

