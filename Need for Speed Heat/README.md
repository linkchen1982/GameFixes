# 《極速快感：熱焰》(Need for Speed™ Heat) PC 版 CPU 高溫與高佔用率排除指南

這份文件記錄了在 PC 平台（特別是搭配多核心處理器如 AMD Ryzen 9 9900X）遊玩《極速快感：熱焰》（Need for Speed™ Heat）時，針對 CPU 溫度異常飆高（常突破 80°C）的成因分析、最佳解決方案與其他替代選項。

---

## 1. 發生了什麼問題？

* **現象**：在遊玩《極速快感：熱焰》時，CPU 溫度異常飆高（常達到 80°C 以上），遠高於遊玩其他遊戲時的正常溫度（約 60°C 上下），連帶導致散熱風扇全速運轉、噪音明顯。
* **根本原因**：這並非電腦散熱系統故障，而是遊戲本身的引擎設定缺陷。本作採用 **寒霜引擎（Frostbite Engine）**，開發團隊在 PC 版移植時未對現代多核心處理器做好執行緒排程與負載上限控制，導致遊戲主程式會無止盡地向所有可用的 CPU 核心發送空轉與輪詢任務（CPU 使用率常態性飆高至 80%～100%），造成不必要的功耗與廢熱。
* **硬體安全說明**：現代 Intel 與 AMD 處理器（如 Ryzen 9000 系列）的設計溫度牆（TjMax）通常為 **95°C～105°C**，80°C 仍處於安全範圍內不會損壞硬體，但透過設定修正可以大幅降低溫度、功耗與風扇噪音。

---

## 2. 怎麼解決？（推薦方案：建立 `user.cfg` 設定檔）

透過在遊戲根目錄手動建立寒霜引擎專用的 `user.cfg` 設定檔，強制限制遊戲可調用的 CPU 核心與執行緒數量，從源頭阻止遊戲無限制佔用處理器資源。

### 步驟一：開啟遊戲安裝資料夾
1. 開啟 **Steam 收藏庫**。
2. 在《極速快感：熱焰》上按右鍵 $\rightarrow$ **「管理」** $\rightarrow$ **「瀏覽本機檔案」**（即可開啟遊戲根目錄，與 `NeedForSpeedHeat.exe` 同層）。

### 步驟二：建立並設定 `user.cfg`
1. 在資料夾空白處按右鍵 $\rightarrow$ 新增 **「文字文件」**。
2. 開啟文件並貼上對應你 CPU 架構的參數（下方以 **AMD Ryzen 9 9900X** 為最佳化範例）：

```text
Thread.ProcessorCount 6
Thread.MaxProcessorCount 6
Thread.MinFreeProcessorCount 0
Thread.JobThreadPriority 0
GstRender.Thread.MaxProcessorCount 12
```
