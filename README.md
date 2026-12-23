# MT6789 CONNSYS Out-of-Tree Kernel Modules (Wi-Fi & BlueZ Bluetooth)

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
