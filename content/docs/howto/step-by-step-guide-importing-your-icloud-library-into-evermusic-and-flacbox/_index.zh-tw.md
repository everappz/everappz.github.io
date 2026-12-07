---
title: "逐步指南：將 iCloud 資料庫匯入 Evermusic 和 Flacbox"
description: "了解如何在 Evermusic 和 Flacbox 中同步和串流 iCloud 音樂資料庫。本指南介紹了串流、元資料讀取和離線同步的最佳實踐。"
date: 2024-11-14
readingTime: 7
tags: ["音樂", "雲端", "串流", "同步", "icloud", "資料庫"]
keywords: ["匯入 iCloud 音樂 Evermusic", "Flacbox iCloud 同步", "Evermusic 從 iCloud 串流", "音樂資料庫 iOS 應用", "Flacbox 元資料讀取器", "iCloud 音樂串流 iPhone"]
---

{{< ls-author-byline >}}


**摘要：** 你可以在 Evermusic 和 Flacbox 中串流 iCloud Drive 音樂資料庫，無需將檔案下載到裝置。在應用程式中連接 iCloud Drive，啟用線上音樂同步來建立資料庫，設定元資料讀取器按藝術家/專輯/類型整理，並可選擇啟用離線模式下載專輯以便在沒有網路的情況下聆聽。這些步驟也適用於 Google Drive、Dropbox、OneDrive 和其他支援的雲端服務。

如何將 iCloud 音樂資料庫與 Flacbox 和 Evermusic 同步以實現流暢播放。最近，我們的一位訂閱者就一個常見問題聯繫了 Everappz 支援團隊：

> "你好 Flacbox 支援團隊，我最近訂閱了 Flacbox 一年，但在正確同步 iCloud 中的音樂方面遇到了很大困難。我的 iCloud 中儲存了大約 60 張各種原聲專輯，我想將它們整合到應用程式中。然而，匯入 Flacbox 資料庫的過程似乎並不像我希望的那樣順暢。即使載入一張專輯到應用程式中也需要非常長的時間。昨天，我花了幾個小時嘗試不同的方法來高效匯入專輯，但沒有找到滿意的解決方案。我希望能獲得任何指導或逐步指南，了解如何匯入 iCloud 音樂（不在 iPhone 上本地儲存）而不會導致過長的載入時間。"

對於許多在 iCloud 中擁有大量音樂資料庫的使用者來說，將檔案整合到 Flacbox 和 Evermusic 中有時會面臨挑戰，特別是在同步速度和效率方面。如果你遇到了類似的問題，本指南將引導你了解簡化匯入流程、最小化載入時間和輕鬆享受音樂的最佳實踐。在本指南中，我們將使用 iCloud 儲存，但這些步驟也適用於應用程式支援的任何其他雲端服務。你將在本指南中看到 Mac 截圖，但在 iPhone 上，畫面和功能位置相同。

## 匯入你的 iCloud 資料庫

首先開啟 [iCloud.com](https://icloud.com) 並建立 Music 資料夾來整理你的資料庫。使用電腦操作更簡單，因為網站支援拖放。

![iCloud Music 資料夾](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_141e817570c34e6a8c528b65a99a5ba4~mv2.png)

等待所有檔案完全上傳到 iCloud 後再繼續。

![iCloud 上傳](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_6f9f363bd64e4ca58190541fcc1ed28e~mv2.png)

開啟應用程式並前往 **連線** 部分。

![連線部分](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_ccfbcec8308d4974b630bd1a0868dfd4~mv2.png)

點選 **連接雲端儲存空間**，然後從可用雲端伺服器清單中選擇 **iCloud Drive**。

![連接雲端服務](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_e0db66985abf49d7833fda296772ddb6~mv2.png)

在下一個畫面上點選 **請選擇一個資料夾**，開啟系統的「檔案」選擇器。

![選擇資料夾](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_ebeb7ebe890e4a9a876de22fbf445896~mv2.png)

這裡的關鍵步驟是先在左側面板中選擇 **iCloud Drive**，然後前往上一步建立的 Music 資料夾，並點選 **開啟** 確認。請注意，Music 資料夾中的檔案帶有雲朵圖示，表示它們儲存在 iCloud 伺服器上，並未下載到你的裝置。這樣設定後，我們就可以直接從 iCloud 串流播放音樂，而不需要下載。

![選擇 iCloud Drive](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_944006734b3f43608c2deb24c56cd9d4~mv2.png)

雲端資料夾新增到應用程式後，會出現在 **連線** 部分。點選它即可查看資料夾內容，並瀏覽其中的子資料夾和檔案。使用選項選單可以重新命名、移動或刪除已連接 iCloud Drive 資料夾中的檔案。

![連線](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_36f1e02d522b4140aa2ecc00e4068387~mv2.png)

要播放儲存在雲端的音訊檔案，只需點選已連接雲端資料夾中的任一檔案，即可啟動音訊播放器。應用程式會串流播放該檔案，而不會將其下載到你的裝置。

![音訊播放器](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_27d2d6ec37c648fdb7e84e82d52eb38b~mv2.png)

如果你想將檔案新增到音樂資料庫，並依演出者、專輯或類型標籤整理曲目，請開啟 **資料庫** 畫面。點選右上角的 **更多操作** 按鈕並選擇 **設定**，進入資料庫設定。

![音樂資料庫設定](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_cb6d59b3af5e466f9875f67199c5df94~mv2.png)

資料庫設定畫面中有多個選項。現在先關注 **雲端儲存空間掃描**。

![線上音樂同步](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_cc7a80af9d394d57979549b0a5b9c91d~mv2.png)

點選 **雲端儲存空間掃描** 進入下一個畫面。首先，使用 **雲端儲存空間掃描** 開關啟用此功能。在 iPhone 上，你還可以選擇同步使用的網路類型：僅 **Wi-Fi** 或 **Wi-Fi 與行動數據**。

![網路類型](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_a5dbaba46cf94db39cea44d0ab0a32e8~mv2.png)

在 **雲端資料夾** 部分，點選 **選取...** 開始選擇資料夾。選擇資料夾後，應用程式會掃描資料夾內容，找到的所有音訊檔案都會出現在 **資料庫** 中。應用程式只會建立指向雲端伺服器上媒體檔案的連結。

![已同步的線上資料夾](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_c5e098f807574914a650ac637bad3b45~mv2.png)

現在，點選已連接的 iCloud 伺服器並選擇音樂資料夾。點選 **完成** 確認你的選擇。

![選擇音樂資料夾](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_dc162bbb32764b359da4789fdb98294d~mv2.png)

應用程式將開始掃描你選擇的資料夾，找到的所有檔案都會出現在你的音樂資料庫中。你還可以設定時間間隔，控制應用程式檢查雲端伺服器更新的頻率。

啟用 **背景掃描** 後，應用程式即使在背景執行也會繼續掃描。我們建議啟用此功能以加快處理速度；但請注意，如果應用程式在背景耗電過多，iOS 可能會將其關閉。

若要加快掃描速度，請啟用背景掃描並開始播放音訊，因為在背景播放音訊可以防止 iOS/macOS 系統卸載應用程式。你也可以在同步過程中讓應用程式保持開啟。

點選 **開始掃描** 開始掃描，並在此畫面底部查看同步進度。

線上同步就介紹到這裡，我們繼續下一步。

## 中繼資料讀取

另一個重要的過程是中繼資料同步。此過程會為新增到音樂資料庫的曲目載入中繼資料，讓應用程式可以根據中繼資料標籤中的資訊，依演出者、專輯和類型將曲目分組。

若要進行設定，請前往 **資料庫** 設定畫面，點選 **中繼資料掃描** 更新設定。

![中繼資料讀取](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_a74acfe948934fa48913bfcd8450b3ab~mv2.png)

**閱讀模式：** 在 **閱讀模式** 部分中，可以任意組合開啟以下三個選項：

- **目前歌曲**：應用程式只讀取目前正在播放的歌曲的中繼資料。如果你的網路連線較慢，請使用此選項，以免中繼資料讀取器向雲端伺服器傳送大量請求而導致播放中斷。
- **播放佇列**：應用程式會讀取音訊播放器佇列中所有歌曲的中繼資料。
- **資料庫**：應用程式會讀取音樂資料庫中所有歌曲的中繼資料。

如果三個選項都關閉，中繼資料讀取器將停用，並顯示檔案名稱而非音訊標籤中的資料。

**中繼資料讀取速度**：你可以調整中繼資料讀取速度以更快載入資料，但請注意這可能會消耗更多電量。此選項僅在 Mac 上提供。如果你想更快更新音樂資料庫的中繼資料，可以考慮使用 Mac 版應用程式，然後透過應用程式設定中的資料備份/還原功能，將音樂資料庫從桌面版轉移到 iOS 版。

**重要的是**，中繼資料讀取器只會更新音樂資料庫中的中繼資料，不會變更儲存在雲端帳號或本機儲存空間中的檔案。如果你想編輯音訊檔案的中繼資料，可以使用內建的標籤編輯器，在選項選單中透過對應的操作即可開啟。

當 **背景掃描** 開關開啟時，中繼資料讀取器會在背景模式下運作。但是，如果應用程式在音訊播放期間耗電過多，iOS 系統可能會將其暫停。若要加快中繼資料讀取速度，請將 iOS 裝置連接充電器，開始播放音訊以讓應用程式在背景保持活躍，並啟用背景中繼資料讀取。或者，你也可以讓應用程式保持開啟，並在應用程式的 **設定 → 視窗** 選單中開啟 **防止螢幕鎖定**。這會停用自動鎖定計時器，讓應用程式持續保持活躍。

**重要的是**，如果你的音樂收藏量很大，建議使用桌面版應用程式進行中繼資料同步。之後，你可以使用應用程式設定中的資料備份和還原功能，將已同步的音樂資料庫從桌面版轉移過來。

啟用 **標準化中繼資料的編碼** 後，應用程式會自動標準化音樂資料庫中所有歌曲的中繼資料編碼。這可以修正編碼損壞的問題（例如在 Windows PC 上編輯檔案後出現的問題），並防止在播放曲目或將曲目新增到資料庫時顯示錯誤的資訊。

**重新載入中繼資料** 操作會將音樂資料庫中的所有檔案標記為缺少中繼資料，進而觸發中繼資料讀取器重新整理資料庫中每個檔案的中繼資料。

點選 **開始中繼資料掃描** 啟動中繼資料讀取器。操作進度將顯示在下方。

## 離線音樂同步

如果你之後決定讓某些專輯在應用程式中可離線使用，有兩種方式：

1. 使用 **下載** 操作，將整個資料夾的內容下載到你的裝置。
2. 使用更進階的 **離線模式**。啟用離線模式後，應用程式會定期檢查雲端資料夾是否有變更，如果發現新檔案，會自動將缺少的檔案下載到你的裝置。

若要為資料夾啟用離線模式，請點選 **更多操作** 按鈕並選擇 **啟用離線模式** 選單項目。

![啟用離線模式](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_f77314386cab41349e0140311515f9f1~mv2.png)

應用程式會將所選資料夾新增到傳輸佇列。你可以在「設定 - 檔案管理器 - 檔案傳輸任務」中查看佇列。

![傳輸佇列](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_12c26a5496ad480caccff79914de7289~mv2.png)

所有已下載的檔案都會出現在 **本機檔案 - 離線資料夾** 部分。當你變更雲端伺服器上的線上資料夾（例如新增、移除或更新檔案）時，應用程式會檢查更新，並同步裝置上該資料夾的本機副本。

現在，開啟 **設定 > 檔案管理器**，在 **離線資料夾** 部分點選 **已同步的離線資料夾**。

在 **已同步的離線資料夾** 畫面上，你可以：

- 手動開始離線資料夾同步
- 在所在資料夾中顯示離線資料夾
- 為此資料夾停用離線模式（這會從你的裝置中移除這些檔案的所有本機副本）

![已同步的離線資料夾](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_bb941f44ec994437a05fc3bcdd121c91~mv2.png)

**同步間隔：** 在同一個 **設定 > 檔案管理器** 畫面中，你可以設定應用程式檢查離線資料夾是否有修改的時間間隔。

**開始掃描**（位於 **設定 > 資料庫 > 掃描本機儲存空間**）：此選項會掃描應用程式 Documents 目錄中的所有本機資料夾，尋找支援的音訊檔案。所有這些本機檔案都會無縫新增到你的音樂資料庫。請注意，儲存在此應用程式以外的本機檔案必須手動新增到音樂資料庫，因為 iOS/macOS 的安全性限制不允許應用程式存取其 Documents 目錄以外的檔案。

**重要：** 建議定期啟動離線音樂同步，讓音樂資料庫與你的本機檔案保持同步。

今天就到這裡！希望本指南能協助你設定雲端伺服器與裝置之間的同步。

## 常見問題

{{% ls-details title="我可以不下載檔案到 iPhone 就串流播放 iCloud 音樂嗎？" closed="true" %}}
可以。在 Evermusic 或 Flacbox 中連接 iCloud Drive 並使用雲端儲存空間掃描後，應用程式會建立指向雲端檔案的連結，並依需求串流播放。除非你明確啟用離線模式，否則檔案不會被下載。
{{% /ls-details %}}

{{% ls-details title="為什麼在 Flacbox 或 Evermusic 中匯入 iCloud 音樂很慢？" closed="true" %}}
匯入緩慢通常是因為透過行動網路連線讀取大型資料庫的中繼資料。請啟用背景掃描，開始播放音訊以讓應用程式保持活躍，並考慮使用 Mac 版完成大型收藏的首次同步。
{{% /ls-details %}}

{{% ls-details title="本指南適用於 iCloud 以外的雲端服務嗎？" closed="true" %}}
適用。相同的步驟也適用於 Google Drive、Dropbox、OneDrive、SMB、WebDAV，以及 Evermusic 和 Flacbox 支援的所有其他雲端服務。
{{% /ls-details %}}

{{% ls-details title="如何將音樂資料庫從 Mac 轉移到 iPhone？" closed="true" %}}
使用應用程式設定中的資料備份/還原功能。先在 Mac 版上同步並讀取中繼資料，建立備份，然後在 iOS 版上還原。這是在 iPhone 上設定大型資料庫最快的方法。
{{% /ls-details %}}

{{% ls-details title="中繼資料讀取器會變更我的原始音訊檔案嗎？" closed="true" %}}
不會。中繼資料讀取器只會更新音樂資料庫中的顯示資訊，不會修改儲存在雲端帳號或裝置上的檔案。若要編輯檔案標籤，請使用內建的標籤編輯器。
{{% /ls-details %}}

{{% ls-details title="如何讓專輯可離線使用？" closed="true" %}}
使用離線模式功能。在任一雲端資料夾上點選更多操作，然後選擇啟用離線模式。應用程式會下載所有檔案，並自動保持與雲端版本同步。
{{% /ls-details %}}
