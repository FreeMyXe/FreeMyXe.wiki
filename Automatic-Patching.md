As of FreeMyXe 1.2, the `FreeMyXe.ini` file can be used to configure automatic patching, skipping the button prompt asking if you want to continue or boot XeLL. A different option can be taken if the system is booted with the eject button, useful if you are using the ABadAvatar entrypoint.

In the **`[Auto]`** section of the INI file, the key **Default** determines what to do if the console is booted normally, and **Eject** determines what to do if the console is booted with the eject button.

**Valid options:**

* "off" - Default, shows FreeMyXe prompt
* "patch" - Auto patch hypervisor/HV and kernel without being asked.
* "xell" - Auto launch XeLL without being asked.

**For example - if you want to automatically patch when booted normally, and boot XeLL if booted with eject:**

```ini
[Auto]
Default=patch
Eject=xell
```

---

Previous versions of FreeMyXe (1.0 - 1.1) allowed configuring automatic patching with `FreeMyXe_auto.txt`. Please see the contents of this file for more information.