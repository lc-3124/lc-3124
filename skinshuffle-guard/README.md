# SkinShuffle Guard

Server-side Fabric patch for Minecraft **26.4.1** that hardens the
`skinshuffle:refresh` compatibility path of **SkinRestorer 2.11.1**.

| | |
|---|---|
| Minecraft | 26.4.1 (protocol 779) |
| Loader | Fabric |
| Side | server |
| Version | 1.0.0 |

## The problem

SkinRestorer registers a serverbound `skinshuffle:refresh` payload for the
SkinShuffle client mod (`SkinShuffleCompatibility.handleSkinRefresh`). The
handler only checks `property.name() == "textures"` and `property.hasSignature()`.
It does **not** validate the signature, the value, or the property set, and the
property is applied straight into the player's `GameProfile` and broadcast to
every client:

```java
Property property = payload.textureProperty();
if (!property.name().equals("textures")) return;
if (!property.hasSignature()) return;
SkinService.applySkin(server, ..., new SkinValue("skinshuffle", null, null, property), ...);
```

On a public server this means:

* any client — not just the SkinShuffle mod — can send `skinshuffle:refresh`
  with an arbitrary `value` and `signature`;
* a malformed `value` makes `JsonUtils.skinPropertyToJson` log
  `Could not parse skin property` on every refresh (log spam);
* arbitrary property content ends up in the profile and is sent to all clients.

## The fix

SkinShuffle Guard hooks the refresh path at mod initialisation and validates the
property before it is applied:

* the signature must be present and match the Mojang signature format;
* the value must base64-decode to a JSON object containing `textures.SKIN.url`;
* invalid properties are dropped instead of applied (and no longer logged on
  every refresh).

The guard is passive: no commands, no config, nothing else touched.

## Installation

1. Download `skinshuffle-guard-1.0.0.jar`.
2. Put it in the server's `mods/` folder (next to
   `skinrestorer-2.11.1+26.4-fabric.jar`).
3. Restart the server.

## Compatibility

* Minecraft 26.4.1 / Fabric Loader 0.14+
* server side only
* works alongside ViaVersion, EasyAuth, VeinMiner, GrimAC and PacketEvents

## Building

```
./gradlew build
```

## Changelog

* **1.0.0** — first release; validation layer for `skinshuffle:refresh`.

## License

MIT
