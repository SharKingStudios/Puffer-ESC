# Puffer ESC Mk1 AM32 firmware

Replace the matching files in [AM32 commit e4c5c23c25695554fc917db217d77ac633ad6d60](https://github.com/am32-firmware/AM32/tree/e4c5c23c25695554fc917db217d77ac633ad6d60), then build the `PUFFER_ESC_MK1_F421` target. My built release binary is in `../Production`.

The target is for an AT32F421G8U7 Puffer ESC Mk1.

`PufferESC-Mk1-AM32.bin` SHA-256: `B67FB9CABF40F43CC01E482DBE3C6E8B4C8B516A61D987FDA9976966E92124E4`

To flash, install an AM32 AT32F421 bootloader configured for PB4 once with SWD/AT-Link, then connect the ESC input and ground to a supported adapter. Use the [AM32 online configurator](https://esc-configurator.com/) to select the local `.bin` file and flash it.
