# RP2040 Doom (ILI9341 LCD) - 開發與編譯紀錄

## 1. 專案背景與輸入 (Input)
*   **參考來源專案**：[kilograham/rp2040-doom](https://github.com/kilograham/rp2040-doom) (原本設計給 VGA 或 DVI 輸出的 RP2040 DOOM)
*   **客製化專案**：[pondahai/rp2040-doom-ili9341](https://github.com/pondahai/rp2040-doom-ili9341)
    *   **修改點 (`//dahai` 標記)**：關閉不必要或衝突的 GPIO，將原本的 `scanvideo` 輸出關閉，改為將緩衝區 (Framebuffer) 輸出至 SPI 介面的 ILI9341 LCD。
*   **編譯環境限制**：
    *   指定使用 **GCC 編譯器 (9.2.1)** (`C:\Users\Dell\.pico-sdk\toolchain\9_2_1`)
    *   指定使用 **Pico SDK 1.5.1** (`C:\Users\Dell\Dropbox\pico\rp2040-doom-ili9341\pico-sdk-1.5.1`)
    *   指定外加庫 **Pico Extras** (`C:\Users\Dell\Dropbox\pico\rp2040-doom-ili9341\pico-extras`)
    *   指定使用編譯型別：ILI9341 LCD

---

## 2. 我們遇到的問題與解決方案 (Modifications & Process)

在將您的原始碼合併回主專案並開始編譯時，我們遇到並隨即解決了以下幾個關鍵的環境與架構問題：

### 🔧 2.1 缺乏 Host (Windows 宿主機) 編譯器
*   **問題**：Pico SDK 在編譯硬體專案前，需要先編譯出在電腦上執行的前置工具 (`pioasm` 與 `elf2uf2`)。但您的電腦缺乏原生的 C/C++ 編譯器，導致無法產生這些工具。
*   **解決**：我們在 CMake 中直接使用**預先編譯好**的執行檔來規避這個問題。
    *   指定 `pioasm` 路徑至 Pico SDK 內建的預編譯版本。
    *   指定 `elf2uf2` 路徑至 Arduino rp2040 core 內建的預編譯版本。

### 🔧 2.2 USB (TinyUSB) 編譯錯誤
*   **問題**：SDK 1.5.1 中的 `tinyusb` 子模組未被初始化，使得 CMake 設定時產生報錯。
*   **解決**：評估現有專案後，確認 Doom 不需要完整的 USB 設備功能支援。因此在 `CMakeLists.txt` 裡面將所有帶有 `_usb` 綴詞的編譯目標（如 `doom_tiny_usb`）註解掉，使編譯流程不被中斷。

### 🔧 2.3 Pioasm 產生版本的相容性問題
*   **問題**：呼叫 `pioasm` 自動產生的 `.pio.h` 標頭檔中，帶有 `.pio_version` 屬性，這屬於 Pico SDK 2.x 的格式，與我們指定的 SDK 1.5.1 不相容。
*   **解決**：撰寫腳本在編譯中途自動過濾（Patch）產生的標頭檔，將 `.pio_version` 移除，完美降級相容 SDK 1.5.1。

### 🔧 2.4 執行檔容量爆增 (肥大)
*   **問題**：第一次編譯產生的 `doom_tiny.uf2` 檔案逼近 800KB，遠大於原本設計的 500多KB。
*   **解決**：發現是因為 CMake 預設為 `Release` 模式。依照 RP2040 的特性，我們加上了 `-DCMAKE_BUILD_TYPE=MinSizeRel` 參數重新編譯，成功將大小瘦身、優化至合乎標準的 **526KB**。

### 🔧 2.5 致命的記憶體重疊 (Memory Overlap) 💥
*   **問題**：原本地圖檔 (`doom1.whx`) 指定寫入 Flash 的位址為 `0x10040000`。透過分析最後編譯出來的程式 ELF 檔，發現主程式碼其實一路佔用到了 `0x1004037C`。這導致新編譯的系統**有將近 892 bytes 與地圖檔發生重疊**，若不處理一定會導致死機或無法載入畫面。
*   **解決**：修改 `src/CMakeLists.txt` 中的 `TINY_WAD_ADDR` 參數：
    *   原本：`0x10040000`
    *   修改後：**`0x10042000`**
    將地圖檔起始位置往後推移了 8KB (0x2000 bytes)，確保與主程式之間有 7KB 以上的緩衝安全帶。

### 🔧 2.6 螢幕偏暗與 Gamma 值調整
*   **問題**：在 ILI9341 螢幕上，預設的遊戲畫面與背光都顯得過於暗沉。之前雖可利用「夜視鏡道具 (pw_infrared)」作弊提亮，但治標不治本。
*   **解決**：我們直接從源頭修改了兩處亮度變數 (`src/pico/i_video.c`)：
    1.  **硬體背光 (Hardware Brightness)**：在 ILI9341 初始化指令中，將 `DCS_WRITE_DISPLAY_BRIGHTNESS` 的值從 `0xaa` (大約 66%) 直接拉滿至 `0xff` (100%)。
    2.  **軟體 Gamma 值 (Software Gamma)**：將 Doom 內建控制亮度的變數 `usegamma` (相當於遊戲中按 F11) 的預設值從 `0` 直接改為最大值 `4`。
    這兩項改動完美解決了畫面偏暗的問題。

---

## 3. 最終生成物 (Output)

我們為您整理好了一個立即可用的套件包，所有的檔案皆存放在 `c:\Users\Dell\Dropbox\pico\gemini\output\`：

1.  **`doom_tiny.uf2`** (526 KB)
    *   最終透過我們解決上述所有問題、完美相容 ILI9341 LCD 的主程式韌體。
2.  **`doom1.whx`**
    *   已轉換好的地圖檔。
3.  **`flash_doom.bat`**
    *   自動上傳腳本。點擊兩下執行後，它會自動將地圖檔燒錄在最新的安全位置 `0x10042000`，並接著把主程式 `.uf2` 燒進去後重新開機。

---

## 4. 音訊系統升級與修復紀錄 (Audio Upgrade)

原本的架構採用了「I2S 模擬 PWM (I2S PWM Hack)」手法，但伴隨明顯的沙沙底噪與音軌過渡不滑順。以下為我們將音質從 5-bit 大幅躍進至 7-bit 高畫質 PWM，同時進行記憶體保衛戰的歷程：

### 🎵 4.1 第一次躍進：8 倍超取樣 (8x Oversampling)
為了解決底噪與解析度問題，我們決定將 I2S 的時鐘頻率「超頻」，讓一個音訊樣本可以被拓展到多個 I2S Frame 中去表達更細膩的佔空比 (Duty Cycle)。

*   **作法**：
    *   將 I2S `sample_freq` 提升為原來的 8 倍 (`44100 * 8 = 352.8 kHz`)。
    *   寫了一套動態生成的演算法，取代舊的固化表 `pwmtable`。
    *   將 1 個 16-bit PCM 音訊樣本，映射成 **256 階 (8-bit)** 的佔空比，並將這 256 個 bit 拆成 8 個 I2S Frame 發送。
    *   為了裝下這 8 倍的資料量，我們將 DMA I2S 記憶體池 (`producer_pool`) 等比例放大。
*   **遭遇危機 (Out Of Memory Crash)**：
    *   新版音效極佳，但系統變得很不穩定：**遊戲會在一秒內死機、或者在過關載入時直接黑屏**。
    *   **Root Cause (根本原因)**：RP2040 只有 264 KB RAM。Doom 引擎需要動態配置大量的 `Z_Zone` 記憶體來載入關卡與貼圖。我們「粗暴地擴張 8 倍 DMA 記憶體」，導致 BSS 區塊吃掉了高達 **211 KB** (211,032 Bytes) 的靜態 RAM。載入第二關時瞬間觸發 OOM (記憶體耗盡) 導致 Crash。

---

### 🎵 4.2 終極解法：4x 原地擴張與極致瘦身 (The Memory-Efficient 4x)
面臨殘酷的硬體限制，我們轉換思維，從單純追求「解析度最高」變為「**音質與記憶體之間的完美平衡**」。

我們退回修改前的版本，實施了以下 **極致客家 (Memory-efficient)** 的最佳化修正：

#### A. 降級為 4 倍超取樣 (7-bit 解析度)
*   放棄 256 階，改為 **4 倍超取樣 (176.4 kHz)**。
*   解析度變為 **128 階 (7-bit)**。雖然少了一位元，但比起原本的 32 階 (5-bit) 仍是 **4 倍的巨幅進步**，人耳聽起來已非常乾淨！

#### B. In-Place 原地陣列展開魔法
*   為了不再宣告任何輔助陣列 (`work_buffer`)，我們利用了指標算術。
*   Doom 引擎會把原始音波寫在 I2S Buffer 的前半部。
*   我們的演算法從 Buffer 的「**最尾端倒著往前算**」。讀取原本的樣本、立刻切分成 4 個 I2S Frame，然後原地覆蓋。這招讓額外陣列的記憶體開銷降幅為 0！

#### C. 縮小基礎音訊切割塊 (Z_Zone 保衛戰)
*   單純不額外宣告還不夠，我們直接對原生的音訊切片動刀。
*   將系統定義的 `AUDIO_BUFFER_SIZE` 攔腰砍半，從 `1024` 降低至 **`512`**。
*   I2S 實體 DMA `producer_pool` 也同步縮為 `512 * 4`。
*   此舉大幅降低了緩衝區等待時間（Latency 變低），同時把擠佔的 RAM 直接吐了出來。

---

### 🎵 4.3 最終成果與數據比較

這場戰役最終贏來了勝利。最終編譯出來的精簡版，BSS 靜態記憶體使用量從原本爆表的 211 KB，**雪崩式下降到了 194 KB (194,648 Bytes)**！

*   **最終表現**：遊戲可以完美的讀取、過關，黑畫面與當機從此不再發生。雖然偶爾會有非常零星的音訊 Buffer Underrun 爆音（因為我們把 Buffer 切很小，CPU 滿載時難免會掉幀），但整體音質的清晰度、底噪的乾淨程度，對比原始的 5-bit PWM 已是天壤之別。

---

## 5. 開發者原始碼修改重點 (Developer Modifications)

為了讓原本設計給 VGA/DVI 輸出的專案能在 SPI 介面的 ILI9341 螢幕上運行，並確保硬體資源不衝突，開發者在原始碼中加入了標記為 `//dahai` 的專屬客製化修改，主要涵蓋以下層面：

### 🛠️ 5.1 顯示驅動切換 (VGA -> SPI LCD)
*   **檔案**：`src/pico/i_video.c`
*   **修改要點**：
    *   **停用 Scanvideo 掃描線生成**：原本的 `render_newhope` 依賴 PIO 產生 VGA 掃描線。開發者在 `fill_scanlines` 中攔截了掃描線的生成 (Scanline Buffer)，改為將這些掃描線資料收集後，直接透過 `spi_write_blocking` 打到 ILI9341 螢幕上。
    *   **SPI 初始化與傳輸**：加入了 ILI9341 專屬的硬體初始化指令 (`display_init`)、位址設定函數 (`display_set_address`)，並啟用了硬體 SPI DMA 以加速畫面更新。

### 🛠️ 5.2 大幅精簡 CMake 配置
*   **檔案**：`src/CMakeLists.txt`, `src/pico/CMakeLists.txt`
*   **修改要點**：
    *   **移除無用腳位與介面**：強制關閉 UART 輸出 (`pico_enable_stdio_uart(doom_tiny 0)`)。
    *   **重新配置 I2C 腳位**：將 I2C 腳位變更以避開 LCD SPI 的腳位衝突，確保周邊按鈕或控制器的運作正常。
    *   **編譯參數最佳化**：加入了 `PICODOOM_RENDER_NEWHOPE=1` 及修改 Scanvideo 的 Buffer Count 設定，以適應新的逐行傳輸模式而不是原本的 VGA 發送模式。

### 🛠️ 5.3 系統時脈與硬體設定
*   **檔案**：`src/i_main.c`
*   **修改要點**：
    *   **超頻與供電**：為負荷 ILI9341 的 SPI 高速傳輸與遊戲運算，開發者解除了預設的防呆保護，強制對 RP2040 進行 **270MHz 超頻** (`set_sys_clock_khz(270000, true)`)，並將核心電壓調高 (`vreg_set_voltage(VREG_VOLTAGE_MAX)`) 確保穩定運行。

### 🛠️ 5.4 控制器與引腳防呆
*   **檔案**：`src/pico/i_input.c`
*   **修改要點**：
    *   在輸入初始化階段，對被 LCD 佔用的 GPIO 進行了過濾與隔離，避免按鍵掃描 (Keypad matrix 或原本的遊戲搖桿) 干擾 SPI 通訊導致畫面破圖。
