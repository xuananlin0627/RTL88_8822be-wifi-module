# RTL8822BE Wi-Fi 韌體安裝指南

在 Linux 上啟用 **Realtek RTL8822BE** PCIe 無線網卡：補上缺少的 `rtw8822b_fw.bin` 韌體，讓核心內建的 `rtw88` 驅動正常運作。

## 適用情況

系統已經偵測到網卡並載入驅動模組，但沒有 Wi-Fi 圖示、`ip link show` 也看不到無線介面。常見原因是核心驅動缺少對應的韌體檔案。

| 項目 | 內容 |
|---|---|
| 網卡晶片 | Realtek RTL8822BE（PCI ID `10ec:b822`） |
| 驅動 | Linux 核心內建 `rtw88`（無須另外編譯） |
| 缺少的檔案 | `rtw8822b_fw.bin` |
| 韌體來源 | [linux-firmware](https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/tree/rtw88) 官方倉庫 |

> **關於模組名稱：** 依核心版本不同，模組名稱可能顯示為 `rtw88_8822be` 或 `rtw_8822be`。以下指令請依你系統上實際顯示的名稱調整。

## 快速開始

```bash
# 1. 建立韌體資料夾並下載韌體
sudo mkdir -p /lib/firmware/rtw88
sudo wget -P /lib/firmware/rtw88 \
  https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/plain/rtw88/rtw8822b_fw.bin

# 2. 重新載入驅動模組
sudo modprobe -r rtw88_8822be
sudo modprobe rtw88_8822be

# 3. 確認結果
lspci -knn | grep Net -A3
ip link show
```

## 詳細步驟

### 步驟 1：確認系統偵測到網卡

```bash
lspci -knn | grep Net -A3
```

預期會看到 `Kernel modules: rtw88_8822be`，但**沒有** `Kernel driver in use` 這一行。這表示核心認得這張網卡，但驅動因缺少韌體而尚未啟用。

### 步驟 2：安裝韌體

**方法 A：直接下載（本專案採用）**

```bash
sudo mkdir -p /lib/firmware/rtw88
sudo wget -P /lib/firmware/rtw88 \
  https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/plain/rtw88/rtw8822b_fw.bin
```

如果你已經用瀏覽器下載了檔案，改用複製的方式：

```bash
sudo mkdir -p /lib/firmware/rtw88
sudo cp ~/Downloads/rtw8822b_fw.bin /lib/firmware/rtw88/
```

**方法 B：安裝發行版的韌體套件**

多數發行版的 `linux-firmware` 套件已經包含此檔案，且之後會隨系統更新：

```bash
# Debian / Ubuntu
sudo apt update && sudo apt install --reinstall linux-firmware
```

### 步驟 3：重新載入驅動

```bash
sudo modprobe -r rtw88_8822be
sudo modprobe rtw88_8822be
```

### 步驟 4：驗證

```bash
lspci -knn | grep Net -A3
```

成功時應顯示：

```text
Kernel driver in use: rtw_8822be
Kernel modules: rtw88_8822be
```

接著確認無線介面已經建立：

```bash
ip link show
```

輸出中出現 `wlan0` 或 `wlp1s0`（名稱依系統而異）即表示啟用成功，系統選單也會出現 Wi-Fi 圖示。

## 疑難排解

| 症狀 | 檢查方式 | 可能的處理 |
|---|---|---|
| 仍然沒有 `Kernel driver in use` | `sudo dmesg \| grep -i rtw` | 若出現 `failed to request firmware`，檢查檔案路徑與檔名是否正確 |
| 找不到 `wlan0` / `wlp*` | `ip link show` | 確認步驟 3 已重新載入模組，必要時重新開機 |
| 有介面但無法掃描網路 | `rfkill list` | 若顯示 `Soft blocked: yes`，執行 `sudo rfkill unblock wifi` |
| 重新開機後失效 | `ls -l /lib/firmware/rtw88/` | 確認檔案仍存在；Debian / Ubuntu 可執行 `sudo update-initramfs -u` |

## 解除安裝

```bash
sudo modprobe -r rtw88_8822be
sudo rm /lib/firmware/rtw88/rtw8822b_fw.bin
```

## 致謝與授權

- 驅動：Linux 核心內建的 `rtw88`，由 Realtek 與 Linux 核心社群維護。
- 韌體：來自 [linux-firmware](https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git) 倉庫。韌體檔案的授權條款請參考該倉庫中的 `LICENCE.rtlwifi_firmware.txt`。本專案僅提供安裝流程說明，不重新散布韌體檔案。
