# HW3：Zynq 透過 SD 卡開機進入 Linux

> 學號：F115112105　姓名：陳昱融

把開機檔、kernel image 和檔案系統放在 SD 卡，讓 Zynq 開發板從 SD 卡開機，並登入 Linux。

- 開機畫面顯示的系統：PetaLinux 2018.3，主機名稱 `hw3_pure`
- Bootloader：FSBL、U-Boot 2018.01
- 終端機：PuTTY（序列埠）

## 作業要求

| 項目 | 內容 | 狀態 |
|---|---|---|
| 基本要求 | 透過 SD 卡開機：① kernel image ② Fs | 完成，見下方執行結果 |
| Bonus | 從 source 自己 build ① Bootloader ② Kernel ③ Fs，設定 config 後開機到 Linux 畫面 | 待補說明 |

題目照片：[docs/requirements.png](docs/requirements.png)

## 開機流程

以下都是[實作影片](docs/demo.mp4)中的序列埠輸出。

**1. 從 SD 卡啟動**

FSBL 顯示 `Boot mode is SD`、`SD Init Done`，接著載入 bitstream，再把控制權交給 U-Boot。

![SD 卡啟動](docs/1_sd_boot.png)

**2. 載入 kernel image**

U-Boot 倒數結束後從 SD 卡讀取 `image.ub`（9,992,172 bytes）。裡面包含三個部分，載入時都會檢查 SHA-1：

| 部分 | 大小 |
|---|---|
| Linux kernel | 3.8 MiB |
| ramdisk（根檔案系統） | 5.8 MiB |
| device tree | 12.9 KiB |

![載入 kernel](docs/2_kernel.png)

**3. 載入 ramdisk 與 device tree，啟動 kernel**

![載入 ramdisk 與 device tree](docs/3_ramdisk.png)

**4. 掛載檔案系統**

kernel 把 ramdisk 解開成 initramfs，作為根檔案系統。之後偵測到 SD 卡（`mmcblk0`，14.8 GiB）的兩個分割區並掛載：

| 分割區 | 檔案系統 |
|---|---|
| `mmcblk0p1` | FAT |
| `mmcblk0p2` | EXT4 |

![掛載 SD 卡分割區](docs/4_mount.png)

**5. 登入 Linux**

以 `root` 登入，出現 `root@hw3_pure:~#`。

![登入 Linux](docs/5_login.png)

## 執行結果

開發板從 SD 卡開機，成功進入 Linux 並登入。

完整影片：[docs/demo.mp4](docs/demo.mp4)

## 程式碼與設定

待補：程式碼截圖。

## Bonus

待補。
