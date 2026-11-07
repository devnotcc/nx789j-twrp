# Manual install of TWRP (without the installer app)

This writes TWRP to the recovery partition of the active slot over EDL (Qualcomm 9008 mode),
with the same Qualcomm tools the installer uses. The installer app does this for you with more
checks and a backup of the recovery it replaces. **Use the app unless you have a reason not to.**

> [!CAUTION]
> Follow the steps exactly, and stop if `check-phone.ps1` says STOP.

## What you need

- A **REDMAGIC 10 Pro or 10S Pro (NX789J)** with the **bootloader unlocked**.
- A Windows 10/11 PC and a USB-C data cable, connected straight to the PC (not through a hub).
- The **ZTE Family Toolbox** (中兴家族工具箱) **1.2.8-beta4**, the tool used to unlock the
  bootloader, linked in
  [this XDA thread](https://xdaforums.com/t/red-magic-11-pro-guide-bootloader-unlock-free-also-support-rm10-pad3pro-z70u-z80u-unlock-zte-family-toolbox.4780930/)
  (made by @SYXZ / 某贼). From it you use `bin\tool\Win\QSaharaServer.exe`, `fh_loader.exe`,
  `qcedlcmdhelper.exe` and the NX789J loader `bin\res\NX789J\devprg`.
- The **Qualcomm 9008 driver**, linked in the toolbox's `刷机驱动和运行库.txt`. The phone in EDL
  then shows up in Device Manager as **Qualcomm HS-USB QDLoader 9008 (COMn)**.
- **zstd** (`zstd.exe` from [facebook/zstd releases](https://github.com/facebook/zstd/releases)).
- From this release: `recovery.img.zst.001`, `SHA256SUMS.txt` and `nx789j-manual-kit.zip`.

## Steps

1. Put the release files, the unzipped kit and `zstd.exe` in one folder (e.g. `C:\nx789j\twrp`),
   then in a Command Prompt there:

   ```bat
   copy /b recovery.img.zst.001 recovery.img.zst
   zstd -d recovery.img.zst
   powershell -Command "(Get-FileHash recovery.img).Hash; Select-String recovery.img SHA256SUMS.txt"
   ```

   The two hashes must be the same.

2. Put the phone in EDL: `adb reboot edl`, or the toolbox's "reboot to 9008" option. The screen
   stays black. Note the COM port in Device Manager; below, replace `COM5` and `C:\toolbox`.

3. Load the programmer and check the phone (reads only):

   ```bat
   set T=C:\toolbox\bin\tool\Win
   "%T%\QSaharaServer.exe" -p \\.\COM5 -s 13:C:\toolbox\bin\res\NX789J\devprg
   "%T%\qcedlcmdhelper.exe" -p COM5 -m xml -f configure_zte.xml
   "%T%\fh_loader.exe" --port=\\.\COM5 --memoryname=ufs --search_path=. --sendxml=read_tables.xml --mainoutputdir=. --skip_config --noprompt
   powershell -ExecutionPolicy Bypass -File check-phone.ps1
   ```

   Continue only if it ends with `OK: safe to continue.` and note the active slot.

4. Write TWRP (slot **A**; use `rawprogram_twrp_slot_b.xml` if the check said B), then restart:

   ```bat
   "%T%\fh_loader.exe" --port=\\.\COM5 --memoryname=ufs --search_path=. --sendxml=rawprogram_twrp_slot_a.xml --mainoutputdir=. --skip_config --noprompt
   "%T%\fh_loader.exe" --port=\\.\COM5 --memoryname=ufs --search_path=. --sendxml=power_reset.xml --mainoutputdir=. --skip_config --noprompt
   ```

   The phone starts the system as usual; `adb reboot recovery` starts TWRP.

## If something goes wrong

If QSaharaServer fails after an earlier attempt, the phone is still in EDL from last time: unplug
it, hold **Power + Volume Up + Volume Down** for about 20 seconds until it restarts, put it back in
EDL and start again at step 3.
