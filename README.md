# device_infinix_X6837-kernel-6.12 (Skeleton + Curated 6.12 Module Lists)

Repository output prebuilt kernel Linux **6.12** untuk **Infinix HOT 40 Pro (`X6837`, MT6789)**
pada **LineageOS 24.0 (Android 17)**.

> **Status:** Repository ini sengaja dibuat sebagai **skeleton terstruktur** tanpa binary kernel palsu/kosong,
> karena kompilasi ACK 6.12 (`CLANG_VERSION=r536225`, `RUSTC_VERSION=1.82.0.p2`) tidak dilakukan di HP Termux ARM64.
> Jalankan `drtechn27/x6837_kernel_manifest-6.12/build_kernel.sh` di build server Linux x86_64
> untuk mengisi artefak berikut secara otomatis:

- `Image.gz` — Kernel GKI 6.12 + `x6837_gki_612.fragment`
- `dtb/mt6789-x6837_h897.dtb` — Device tree MT6789 X6837
- `dtbo.img` — DTBO overlay (lihat catatan `mt6789-x6837_h897-overlay.dts` di `docs/`)
- `kernel-headers/` — UAPI/kernel headers hasil `make headers_install` / `modules_prepare`
- `ramdisk/*.ko` — Modul vendor_boot ramdisk (sesuai `ramdisk/modules.load` & `ramdisk/modules.load.recovery`)
- `vendor_dlkm/*.ko` — Modul vendor_dlkm (sesuai `vendor_dlkm/modules.load`)

## Daftar Modul 6.12 Terkurasi (Terverifikasi terhadap Kbuild & GKI `modules.bzl`)
- `ramdisk/modules.load`: **107** modul (mencakup `mtk-dbg-stubs.ko`, `mtk_conn_pwr.ko`, dan rename 5.10->6.12 seperti `mtk-sd.ko`, `tran-fp.ko`, `mtk-devinfo.ko`, `mtk-dramc.ko`, `pmic-lbat-service.ko`, `mtk-*-throttling.ko`).
- `ramdisk/modules.load.recovery`: **127** modul.
- `vendor_dlkm/modules.load`: **98** modul (mencakup `aw87xxx_main.ko`, `ocp81375.ko`, `nfc_i2c.ko`, `camera_isp.ko`, `cam_qos.ko`, `camera_eeprom.ko`, `camera_mem.ko`, `main2af.ko`/`main3af.ko`/`subaf.ko`/`sub2af.ko`, `mtk-vow.ko`/`mtk-scp-vow.ko`, `widevine_driver.ko`, `wmt_drv.ko`, `wlan_drv_gen4m_6789.ko`, `bt_drv_connac1x.ko`, `fmradio_drv_mt6631_6635.ko`, `gps_drv_stp.ko`, `gps_pwr.ko`, `mali_kbase_mt6789.ko`, `mtk-vcodec-{dec,enc}.ko`, `jpeg-driver.ko`, `mt635x-efuse.ko`).

Modul WIP yang **belum** masuk `modules.load` (membutuhkan port 6.12 di server build):
`camera_dip_isp6s.ko`, `camera_fdvt_isp51.ko`, `camera_rsc_isp60.ko`, `fpsgo.ko`, `device-apc-*.ko`, `isee.ko`, `mtk_disp_sec.ko`, `cmdq-sec-drv.ko`.
