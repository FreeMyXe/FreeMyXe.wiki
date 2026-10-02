As of FreeMyXe 1.2, the `FreeMyXe.ini` file can be used to configure the plugin loader system, enabling loading a small number of system-level plugins after FreeMyXe applies its patches.

In the **`[Plugins]`** section of the INI file, there is expected to be one (or more) `plugin` entries, where the value is the filename of the plugin you want to load. All plugin files must be located in the "BadUpdatePayload" folder on your USB drive, along with FreeMyXe itself.

**For example - if you want to load [RB3Enhanced](https://rb3e.rbenhanced.rocks/):**
```ini
[Plugins]
plugin=RB3ELoader.xex
```