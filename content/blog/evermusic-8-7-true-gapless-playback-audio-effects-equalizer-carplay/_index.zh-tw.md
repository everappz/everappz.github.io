---
title: "Evermusic 8.7：真正的無縫播放、音訊效果、音量正規化、全新設計的等化器"
date: 2026-07-05
description: "面向 iPhone、iPad 和 Mac 的 Evermusic 8.7 新增真正的無縫播放、五種錄音室級音訊效果（殘響、延遲、破音、壓縮器、交叉饋送）、EBU R128 音量正規化、支援匯入/匯出預設的全新 10 段等化器、重建的支援 FLAC 與 Ogg Vorbis 的 AVAudioEngine 串流引擎，以及更快、更準確的 CarPlay 和 Now Playing。"
keywords: ["Evermusic 8.7", "Evermusic 更新", "真正無縫播放 iPhone", "無縫音樂播放器 iOS", "無縫播放 CarPlay", "音樂播放器音訊效果 iPhone", "reverb delay distortion compressor crossfeed iOS", "交叉饋送耳機 iOS", "音量正規化 iPhone", "響度正規化音樂播放器", "EBU R128 正規化 iOS", "replay gain 替代方案 iPhone", "10 段等化器 iPhone", "圖形等化器 iOS 應用", "等化器預設匯入匯出", "FLAC 播放器 iPhone", "Ogg Vorbis 播放器 iOS", "無損音樂播放器 iPhone 2026", "AVAudioEngine 音樂播放器", "CarPlay 音樂播放器 iPhone", "Now Playing 鎖定畫面準確性", "雲端音樂播放器 iOS 2026"]
tags: ["Evermusic", "Evermusic 8.7", "無縫播放", "音訊效果", "殘響", "延遲", "破音", "壓縮器", "交叉饋送", "音量正規化", "EBU R128", "等化器", "FLAC", "Ogg Vorbis", "CarPlay", "Now Playing", "Liquid Glass", "新功能"]
cascade:
  type: docs
authors:
  - name: "Artem Meleshko"
    link: "https://www.linkedin.com/in/artem-meleshko/"
    image: "/images/about/artem-meleshko-founder-everappz.webp"
---

{{< ls-author-byline >}}

**重點速覽：** [Evermusic 8.7](/products/evermusic) 是一次面向 iPhone、iPad 和 Mac 的音質更新。它帶來了**真正的無縫播放**（曲目之間沒有停頓、喀噠聲或滴答聲）、一整套**錄音室級音訊效果**——Reverb、Delay、Distortion、Compressor 和 Crossfeed——以及**EBU R128 音量正規化**，無需 ReplayGain 標籤即可讓歌曲之間的響度保持一致。**10 段等化器**經過重新設計，配有新滑桿、更快的預設切換、可匯入匯出的自訂預設，以及更好的橫向和 iPad 版面配置。在底層，一個**重建的 AVAudioEngine 串流引擎**提升了可靠性和格式支援，包括 **FLAC** 和 **Ogg Vorbis**。**CarPlay** 和 **Now Playing** 在鎖定畫面、車內以及透過耳機遙控時都更快、更準確。

---

## 大家好！

Evermusic 8.7 現已可供下載。這次更新的核心，就是你的音樂*聽起來*如何。我們重建了播放引擎以實現真正的無縫播放，加入了一套錄音室級的音訊效果，引入了響度正規化，並從滑桿開始徹底重新設計了等化器。這一切都包裹在 Apple 全新的 **Liquid Glass** 設計之中。

[從 App Store 下載 Evermusic 8.7](https://apps.apple.com/app/evermusic-offline-music-player/id885367198)，或從你現有的版本更新。Evermusic 可免費下載，並提供選用的應用程式內升級。

## 真正的無縫播放

無縫播放意味著兩首曲目之間的靜音消失了。沒有停頓、沒有喀噠聲、沒有滴答聲——目前歌曲直接流入下一首。它對那些被設計成一個整體來聆聽的音樂最為重要：**現場錄音、DJ 混音、古典作品和概念專輯**，其中一首曲目直接淡入到另一首。

下面是技術上的變化。Evermusic 的音訊引擎同時保持兩首曲目處於執行狀態：你正在聽的那一首和佇列中的下一首。目前曲目播放時，下一首已經在背景被**擷取、解碼並預先緩衝**。當目前曲目到達結尾時，引擎會**在播放器內部、而非在音訊串流內部**交接給下一首。輸出算繪迴圈持續從連續的環形緩衝區取出音訊取樣，從不停止，因此聽眾永遠聽不到邊界。切換發生在取樣之間，這正是沒有可聞間隙的原因。

無論檔案在你的裝置上、雲端還是媒體伺服器上，其運作方式都相同——對於遠端來源，預緩衝只是稍微提早開始。

## 錄音室級音訊效果

Evermusic 8.7 新增了五種可疊加在音樂之上的即時音訊效果。每一種都作為播放引擎中的原生音訊處理節點執行，因此它適用於你播放的所有內容——本機檔案、雲端串流和網路電台皆可——且不重新編碼。

每種效果都隨附一個**精選的預設庫**，讓你一鍵獲得出色的聲音，而 Evermusic 會跨工作階段**記住你確切的設定**。調整任何控制項，效果都會切換為**手動**狀態，因此你始終知道自己何時偏離了預設。

### Reverb（殘響）

增添空間感，從緊湊的房間到大教堂。基於 Apple `AVAudioUnitReverb` 建構，它提供 **13 種空間預設**（Small Room、Medium Hall、Plate、Cathedral 等）以及從 0 到 100% 的**乾濕混合**控制項，讓你決定要增添多少空間感。

### Delay（延遲，回聲）

帶有 **10 種預設** 的經典回聲——Slapback、Tape Echo、Dub、Ambient 等。你可以設定**延遲時間**（最長 2 秒）、**回授**（重複次數）、用於溫暖化重複聲的**低通截止**，以及**乾濕混合**。

### Distortion（失真）

從微妙的顆粒感到徹底的低傳真破壞，由 `AVAudioUnitDistortion` 驅動，配有 **22 種特色預設**（Bit Brush、Cellphone Concert、Radio Tower 等）、一個 **pre-gain** 驅動控制項，以及乾濕混合，讓你把效果重新混回乾淨訊號。

### Compressor（壓縮器）

一個動態處理器（Apple `AUDynamicsProcessor`），可拉平響與輕的段落。它提供完整的專業控制項集——**閾值、比率/餘裕、起音、釋音、擴展和補償增益**——並配有針對真實情境調校的 **10 種預設**：其中包括 Voice / Podcast、Late Night、Movie Dialog、Streaming Match 和 Maximum Loudness。

### Crossfeed

Crossfeed 透過把一點左聲道混入右聲道、反之亦然，使耳機聆聽更自然，就像你的耳朵聽到真實喇叭那樣。它基於著名的 **Bauer stereophonic-to-binaural (bs2b)** 演算法建構，可控制**饋送量**和**截止頻率**，並配有 **6 種預設**，包括發燒友最愛的 *Chu Moy* 和 *Jan Meier* 設定。它對 1960 和 1970 年代較老的硬聲像立體聲混音尤其有效。

## 音量正規化

有沒有做過這樣的播放清單：一首曲目震耳欲聾，下一首卻輕如耳語？音量正規化解決了這個問題。Evermusic 8.7 採用 **EBU R128 響度測量**（與廣播及串流服務所用的 ITU-R BS.1770 標準相同）來測量每首曲目真實的感知響度，並將其溫和地引向一個一致的目標。

與 ReplayGain 不同，它**無需**在檔案中包含任何標籤，也**不會**修改你的音訊。它對你播放的一切即時運作，包括雲端串流和現場電台，並在你拖動進度或切換曲目時乾淨地重設。

四個預設涵蓋常見情形：

- **Light** — 溫和拉平（目標 −20 LUFS）。
- **Standard** — 預設，串流式響度（目標 −16 LUFS，對輕的曲目最高提升 +12 dB）。
- **Strong** — 面向非常混雜的曲庫的激進匹配（目標 −14 LUFS）。
- **Night** — 更安靜、更一致，適合低音量的傍晚聆聽（目標 −23 LUFS）。

你再也不必在歌曲之間去搆音量鍵了。

## 全新設計的等化器

Evermusic 的 **10 段圖形等化器** 迎來了徹底重新設計。這些頻段涵蓋 **32 Hz 到 16 kHz**（32、64、125、250、500 Hz，1、2、4、8、16 kHz），每個頻段均可在 **−12 dB 到 +12 dB** 之間以精細的 0.1 dB 步進調整，並配有 −24 dB 到 +24 dB 的**前置放大器**，以防提升時削波。

8.7 中的新變化：

- **全新滑桿** — 精確、靈敏的控制項，採用原生 iOS 26 系統滑桿外觀和 **Liquid Glass** 材質。
- **更快、更順滑的預設切換** — 即時在預設之間跳轉，直向採用重新設計的水平預設列，橫向採用垂直預設欄。
- **橫向和 iPad 上更好的版面配置** — 滑桿和預設選擇器會重新排布以利用額外的寬度，而不是擠在手機大小的一欄裡。
- **自訂預設** — 建立並儲存你自己的曲線，重新排序，並將預設**匯入和匯出**為 `.eqp` 檔案，以在裝置之間遷移或分享。

等化器在引擎中原生執行（`AVAudioUnitEQ`），因此它適用於每一種來源，並在支援的情況下也可透過 AirPlay、Chromecast 和 CarPlay 運作。

## 重建的播放引擎

在底層，Evermusic 8.7 執行在一個**重建的串流引擎**上，它基於 Apple `AVAudioEngine` 並配有自訂算繪管線。正是它讓無縫交接、效果鏈和等化器成為可能，也讓日常播放更加可靠。

- **改進的格式支援** — 包括 **FLAC**（透過 Core Audio）和 **Ogg Vorbis**（透過 `libvorbisfile`），以及 MP3、AAC、Apple Lossless (ALAC)、WAV、AIFF、AC-3、CAF 等。
- **更聰明的緩衝** — 一個自適應的預緩衝會隨你的連線伸縮，配合一個持續為輸出供料的環形緩衝區，讓短暫的網路卡頓不至於變成斷音。
- **自動復原** — 一個重新緩衝狀態機以及帶退避的重試邏輯，會在訊號微弱的瞬間過後乾淨地恢復播放，而不是停止曲目。
- **更少的中斷** — 同一個引擎驅動本機檔案、雲端串流、媒體伺服器和網路電台，因此各處行為一致。

## Now Playing 與 CarPlay

那些你在聆聽時真正會看的畫面——**鎖定畫面**、**CarPlay** 以及你車上或耳機上的遙控按鈕——在 8.7 中更準確、更快。

- **更準確的 Now Playing 資訊。** Evermusic 在發布前會在鎖定保護下擷取播放器的狀態，因此標題、已播時間、時長和播放/暫停狀態在鎖定畫面或車內永遠不會彼此矛盾。緩衝和載入狀態現在能被正確回報，而不再在曲目仍在擷取時顯示「正在播放」。
- **可靠的遙控控制。** 播放、暫停、下一首、上一首、拖動、跳過、隨機、重複和播放速率，都能從耳機按鈕、車載控制和鎖定畫面一致地回應，由 `MPRemoteCommandCenter` 驅動。
- **更快的 CarPlay 封面。** 專輯封面現在在長清單中的載入速度快了數倍（批次處理節奏從 1.0 秒縮短到 0.25 秒，首個可見畫面立即載入），並且現在會出現在此前不顯示封面的 iOS 26 CarPlay 精簡清單列中。
- **CarPlay 排序與穩定性修正。** 大型曲庫上的排序更快，並針對捲動長清單時的邊緣情況當機做了強化。
- **限流的中繼資料更新。** Now Playing 和遙控命令的更新經過限流，使快速變化不再淹沒系統，從而讓鎖定畫面和 CarPlay 控制項保持回應。

## 其他改進

- 全應用程式範圍的 **Liquid Glass 設計** 優化——半透明表面、更順滑的動畫，以及 iOS、iPadOS 和 macOS 上更精緻的控制項。
- **全新主畫面小工具**，採用改進的更新邏輯，讓它們保持同步而不額外耗電。
- 針對近期 iOS 版本的修正。
- 多種語言的本地化修正。
- 基於你們的電子郵件和 App Store 評價做出的許多較小改進。

## 這次更新為何重要

Evermusic 8.7 圍繞一個理念打造：**你的音樂應當在任何來源上都呈現最佳聽感。**

1. **整張專輯，如其所願。** 真正的無縫播放意味著現場 set、DJ 混音和概念專輯終於能以藝術家母帶時的方式播放。
2. **口袋裡的錄音室。** Reverb、Delay、Distortion、Compressor、Crossfeed、全新設計的等化器和響度正規化，讓你對自己的聲音擁有真正的掌控，而不只是一個開關。
3. **隨處一致的體驗。** 本機檔案、雲端硬碟、媒體伺服器和網路電台都經由同一個重建的引擎執行，還有準確的 Now Playing 和更快的 CarPlay 錦上添花。

## 取得 Evermusic 8.7

[**從 App Store 下載 Evermusic**](https://apps.apple.com/app/evermusic-offline-music-player/id885367198)，或在 App Store 中更新。Evermusic 可免費下載，並為進階功能提供選用的應用程式內升級。

如果你喜歡這款應用程式，請在 App Store 上留下評分——這真的很有幫助。有回饋或遇到問題？請寄電子郵件到 **support@everappz.com**。我們會閱讀每一則訊息。

## 常見問題

{{% ls-details title="Evermusic 8.7 有哪些新功能？" closed="true" %}}
Evermusic 8.7 新增真正的無縫播放、五種錄音室級音訊效果（Reverb、Delay、Distortion、Compressor 和 Crossfeed）、EBU R128 音量正規化、帶自訂預設和匯入/匯出的全新 10 段等化器、重建的 AVAudioEngine 串流引擎（格式支援改進，包括 FLAC 和 Ogg Vorbis）、更快更準確的 CarPlay 和 Now Playing、Liquid Glass 設計更新、煥新的主畫面小工具，以及錯誤和本地化修正。
{{% /ls-details %}}

{{% ls-details title="Evermusic 有真正的無縫播放嗎？" closed="true" %}}
有。從 Evermusic 8.7 起，播放真正做到無縫：曲目之間沒有停頓、喀噠聲或滴答聲。引擎在目前曲目播放時預先緩衝並解碼下一首，並在連續的環形緩衝區上於音訊取樣之間完成交接，因此切換不可聞。它適用於本機檔案、雲端串流和媒體伺服器，非常適合現場專輯、DJ 混音和概念專輯。
{{% /ls-details %}}

{{% ls-details title="Evermusic 8.7 包含哪些音訊效果？" closed="true" %}}
五種即時效果：**Reverb**（13 種空間預設，乾濕混合）、**Delay/Echo**（10 種預設，含延遲時間、回授、低通和混合）、**Distortion**（22 種特色預設，含前級增益和混合）、**Compressor**（一個完整的動態處理器，含閾值、比率、起音、釋音、擴展和補償增益，外加 10 種預設），以及 **Crossfeed**（Bauer bs2b 耳機 Crossfeed，含饋送量和截止控制項及 6 種預設）。每種效果都隨附精選預設，你的自訂設定會跨工作階段被記住。
{{% /ls-details %}}

{{% ls-details title="什麼是 Crossfeed，我為什麼要用它？" closed="true" %}}
Crossfeed 會將每個立體聲聲道經過濾波的一小部分混入另一個聲道，就像你的耳朵在房間裡自然聽到真實喇叭那樣。在耳機上，這會減輕硬聲像錄音那種誇張的「在腦袋裡」的分離感，讓長時間聆聽更舒適。Evermusic 採用著名的 Bauer stereophonic-to-binaural (bs2b) 演算法，並包含 Chu Moy 和 Jan Meier 等預設。它對 1960 和 1970 年代較老的立體聲混音尤其有效。
{{% /ls-details %}}

{{% ls-details title="Evermusic 中的音量正規化如何運作？" closed="true" %}}
Evermusic 8.7 使用 EBU R128 標準（ITU-R BS.1770）即時測量每首曲目的感知響度，並溫和地將電平調向一個一致的目標，使曲目之間不會在音量上跳變。它無需 ReplayGain 標籤，也不會改動你的檔案。共有四個預設——Light（−20 LUFS）、Standard（−16 LUFS）、Strong（−14 LUFS）和 Night（−23 LUFS）——正規化會在你拖動進度或切換曲目時乾淨地重設。
{{% /ls-details %}}

{{% ls-details title="Evermusic 的音量正規化和 ReplayGain 是一回事嗎？" closed="true" %}}
它實現相同的目標——曲目之間響度一致——但運作方式不同。ReplayGain 依賴儲存在檔案內部的響度標籤。Evermusic 的正規化器使用 EBU R128 即時測量響度，因此它對任何來源都有效，包括雲端串流和網路電台，即使檔案完全沒有標籤也可以。
{{% /ls-details %}}

{{% ls-details title="Evermusic 的等化器有多少個頻段，我能建立自己的預設嗎？" closed="true" %}}
Evermusic 等化器是一個涵蓋 32 Hz 到 16 kHz 的 10 段圖形等化器，每個頻段可在 −12 dB 到 +12 dB 之間以 0.1 dB 步進調整，並配有 −24 dB 到 +24 dB 的前置放大器。它包含內建預設，允許你建立並儲存自訂預設，並支援將預設匯入和匯出為 .eqp 檔案，以便在裝置之間遷移或分享。
{{% /ls-details %}}

{{% ls-details title="Evermusic 8.7 的等化器有什麼變化？" closed="true" %}}
等化器經過重新設計，配有全新、更精確的滑桿，採用 iOS 26 系統滑桿和 Liquid Glass 外觀，預設切換更快更順滑，並在橫向和 iPad 上有更好的版面配置（直向為水平預設列，橫向為垂直預設欄）。支援自訂預設和 .eqp 匯入/匯出。
{{% /ls-details %}}

{{% ls-details title="Evermusic 8.7 支援 FLAC 和 Ogg Vorbis 嗎？" closed="true" %}}
支援。重建的引擎可播放 FLAC（透過 Core Audio）和 Ogg Vorbis（透過 libvorbisfile），以及 MP3、AAC、Apple Lossless (ALAC)、WAV、AIFF、AC-3、CAF 等，來源可以是本機檔案、雲端硬碟和媒體伺服器。
{{% /ls-details %}}

{{% ls-details title="CarPlay 和鎖定畫面上有哪些改進？" closed="true" %}}
CarPlay 專輯封面在長清單中的載入速度快了數倍，並且現在會出現在此前不顯示封面的 iOS 26 精簡清單列中。鎖定畫面和 CarPlay 上的 Now Playing 資訊更準確——標題、已播時間、時長和播放/暫停狀態被一起擷取，因此不會彼此矛盾，緩衝狀態也能被正確回報。遙控控制（播放、暫停、下一首、上一首、拖動、隨機、重複、速率）能從耳機和車內可靠回應，大型曲庫上的 CarPlay 排序也更快。
{{% /ls-details %}}

{{% ls-details title="音訊效果和等化器在雲端串流播放和 CarPlay 下有效嗎？" closed="true" %}}
有效。效果、等化器和音量正規化都在播放引擎內部原生執行，因此它們適用於 Evermusic 播放的所有內容——本機檔案、雲端硬碟、媒體伺服器和網路電台——並在 CarPlay 播放期間持續運作，在支援的情況下也可透過 AirPlay 和 Chromecast 運作。
{{% /ls-details %}}

{{% ls-details title="Evermusic 8.7 更新是免費的嗎，它支援哪些裝置？" closed="true" %}}
是的。Evermusic 可從 App Store 免費下載，8.7 對現有使用者是免費更新，並為進階功能提供選用的應用程式內升級。它可在 iPhone、iPad 和 Mac 上執行。CarPlay 需要一輛相容 CarPlay 的車輛或主機。
{{% /ls-details %}}
