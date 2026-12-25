# MT6789 CONNSYS Out-of-Tree Kernel Modules (Archived / Superseded)

> **ARCHIVED / SUPERSEDED**: These out-of-tree modules have been replaced by the clean in-tree Linux 7.4 driver stack in [`cpday11-dev/linux` (`cpday11-7.4`)](https://github.com/cpday11-dev/linux/tree/cpday11-7.4):
> - `drivers/soc/mediatek/mtk_connsys/` (`mtk-connsys` core, BTIF, STP, WMT)
> - `drivers/bluetooth/btmtk_stp.c` (`btmtk_stp` native BlueZ HCI transport)
> - `drivers/net/wireless/mediatek/mtk_connsys_wifi/` (`mtk-connsys-wifi` mac80211 dual-band Wi-Fi)
> - `Documentation/devicetree/bindings/soc/mediatek/mediatek,mt6789-connsys.yaml`
>
> This repository is kept archived for historical reference only.

Out-of-tree MediaTek MT6789 (`SOC2_2` + `MT6631` A-die) connectivity kernel modules ported to **Mainline Linux 7.4** for **Coolpad CPDAY11**:

- `btif_drv` — MT6789 BTIF DMA/FIFO transport
- `connadp` — CONNSYS adapter / EMI / power-on bridge
- `wmt_drv` — WMT state machine & firmware loader
- `wmt_chrdev_wifi` — Wi-Fi character device interface
- `wlan_drv_gen4m_6789` — Gen4m 2.4/5 GHz Wi-Fi driver (with dynamic stock LK EMI `MEMREMAP_WC`, WoWLAN-gated `irq_wake`, and non-waking `CONN_LOG_IRQ` for PSCI `s2idle` deep standby)
- `hci_mtk_stp` — Native Linux BlueZ HCI transport over STP/WMT (Classic + BLE 5.0)

## Building

```bash
make -C /path/to/linux-7.4 M="$PWD" ARCH=arm64 LLVM=1 modules
```
