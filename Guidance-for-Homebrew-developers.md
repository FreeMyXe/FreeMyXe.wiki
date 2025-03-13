FreeMyXe tries to make things as identical to a usual RGH/JTAG environment as possible, but there's a few things you might want to do differently in any homebrew, game code mods, or plugins that you develop.

**This is information to anyone developing XEX homebrew, it is not useful for you if you just want to *use* homebrew.**

## Use XexTool to encrypt as retail before releasing

A 360 running FreeMyXe can't boot devkit-encrypted XEX files, even if it can boot unsigned ones.

You can use XexTool to re-encrypt your homebrew as retail - `XexTool.exe -m r -e e -r a YourHomebrew.xex` - if you use any DLLs, make sure they're retail-crypted too.

## Catch any crashes / stability test your code

Dashlaunch usually intercepts crashes on an RGH/JTAG so it's not as big of a deal, and even if you crash harder than that, rebooting takes only up to a minute on a well-installed RGH. Under FreeMyXe, any uncaught exceptions will just crash the entire system, and force the user to run the exploit again which can take several hours.

You can add your own crash and exception handler using C++ try/catch blocks (or something custom), and/or you can stability test your code to make sure it will never crash no matter what files a user throws at your app.

## Keep required reboots to a minimum

Try to do as much as you can at runtime. Any reboots, either requested or forced, will mean the user has to run the exploit again which can take a few hours.

## DO NOT WRITE TO THE NAND

**DO NOT WRITE TO THE NAND.** Do not add or replace any files on the flash. Do not write to the NAND.

## Use the `rbtr` syscall 0 instead of HvxExpansions

Some homebrew and plugins might want to read/write to the hypervisor and will use a HvxExpansion to do this. While FreeMyXe beta3 adds support for this, it's recommended to either outright not require reading/writing to the hypervisor (recommended), or using the Freeboot extensions to syscall 0/HvxGetVersions:

```c
#include <stdint.h>

uint64_t __declspec(naked) HvxGetVersions(uint32_t magic, int op, uint64_t source, uint64_t dest, uint64_t length) {
    __asm
    {
        li r0, 0x0
        sc
        blr
    }
}
```

With "magic" set to `0x72627472` ('rbtr') and "op" set to 5, it acts as a physical memcpy from the source address to the destination address, of "length" number of bytes. **Note that the addresses are real-mode addresses - any unencrypted physical memory must be addressed as e.g. `0x8000000000000000 | MmGetPhysicalAddress(buffer)` to ignore HRMOR and not use encryption.**

This syscall will work across FreeMyXe/BadUpdate exploited consoles, RGH/JTAG consoles, and RGLoader devkits.

## Open source!

It's your own choice whether to release source code of anything you make (as long as the licenses of any other code you use allow it), but I personally think everything should be open source so that people, such as myself, could go in and fix issues that come up in the future, whether it be running under FreeMyXe or something else. Effort is zero for you, and the payoff is future proofing your work in case you don't want to, or can't, work on it anymore.