FreeMyXe 1.0 and later support automatic patching, skipping the button prompt asking if you want to continue or boot XeLL.

To configure this, edit the file named `FreeMyXe_auto.txt` and place it in your BadUpdatePayload folder.

```
off
# off   = Default.
# patch = Auto patch hypervisor/HV and kernel without being asked.
# xell  = Auto launch XeLL without being asked.
#
# https://github.com/FreeMyXe/FreeMyXe/wiki/Automatic_Patching
```

The first line should be the mode you want to automatically boot to, with "patch" patching the hypervisor/kernel and "xell" booting into XeLL Reloaded.
