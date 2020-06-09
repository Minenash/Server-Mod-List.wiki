There are two ways to set up the config:
* As a list of Mods
* For a Modpack

## List of Mods

In this setup, there are 4 lists: `Required`, `Recommended`, `Supported`, and `Secret`. Required are mods that are required to join the server. This list is used in the compatibility check. Recommended mods are mods that aren't strictly neccarry, but are highly recommended. Supported mods are mainly for mods that are mainly client-side based, but require a server part. The rest of the mods installed on the server will be automatically added to the `Hidden` list, which the user would need to press the debug button to see. This is so, users can debug what's causing a compatibility issue, even when they have the required mods. But what if there's certain mods you don't want the player to know about? That's where the `Secret` list comes in, any mod in this list will not be sent to the client.

By default, the mod will auto-create one for you. Any mod that isn't marked as a library/api will be in the required list, this mod will be put into the supported list, and the library/apis will go in the hidden list. It also marks the config as "auto". If you want to manually change the list, don't forget to remove the auto property by either setting it to false, or just plain deleting it.

An example file:
```json
{
  "auto": true,
  "mods": {
    "required": ["blockus"],
    "recommended": [],
    "supports": ["servermodlist"],
    "secret": []
  }
}
```

## Modpacks

Want to just say "use this modpack", then this is the option for you. This format is pretty self-explanatory, so I'll just give you an example.

```json
{
  "modpack": {
    "name": "Example Name",
    "version": "v1.0.0",
    "description": "A really good modpack",
    "link": "*A link to a curseforge modpack*",
    "image": "*Link to image that would render instead of the name, version and description. Still populate those fields because players are allowed to opt-out of this*"
  }
}
```
```