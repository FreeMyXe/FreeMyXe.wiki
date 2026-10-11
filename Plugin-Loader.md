As of FreeMyXe 1.2, the `FreeMyXe.ini` file can be used to configure the plugin loader system, enabling loading a small number of system-level plugins after FreeMyXe applies its patches.

In the **`[Plugins]`** section of the INI file, there is expected to be one (or more) `plugin` entries, where the value is the filename of the plugin you want to load. All plugin files must be located in the "BadUpdatePayload" folder on your USB drive, along with FreeMyXe itself.

**For example - if you want to load [RB3Enhanced](https://rb3e.rbenhanced.rocks/):**
```ini
[Plugins]
plugin=RB3ELoader.xex
```

## Plugin Compatibility Table

These are all the plugins that we have been informed work/don't work.

(Plugins developed in large part with AI, as well as trainers/cheats and plugins related to the XBOX network, will not be listed here.)

| Plugin | Link | Status |
|--------|------|--------|
| `RB3ELoader.xex` | https://rb3e.rbenhanced.rocks/ | ✅️ **Works**, but you need the [latest nightly build](https://rb3e.rbenhanced.rocks/nightly.html) of RB3Enhanced. |
| `xbdm.xex` | N/A | ❌️ **Does not work**, requires Dashlaunch. |
| `JRPC2.xex` | N/A | ❌️ **Does not work**, requires XBDM. |
| `XDRPC.xex` | N/A | ❌️ **Does not work**, requires XBDM. |