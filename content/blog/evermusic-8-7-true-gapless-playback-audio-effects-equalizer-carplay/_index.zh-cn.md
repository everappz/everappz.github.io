---
title: "Evermusic 8.7：真正的无缝播放、音频效果、音量标准化、全新设计的均衡器"
date: 2026-07-05
description: "面向 iPhone、iPad 和 Mac 的 Evermusic 8.7 新增真正的无缝播放、五种录音棚级音频效果（混响、延迟、失真、压缩器、交叉馈送）、EBU R128 音量标准化、支持导入/导出预设的全新 10 段均衡器、重建的支持 FLAC 与 Ogg Vorbis 的 AVAudioEngine 流式引擎，以及更快、更准确的 CarPlay 和 Now Playing。"
keywords: ["Evermusic 8.7", "Evermusic 更新", "真正无缝播放 iPhone", "无缝音乐播放器 iOS", "无缝播放 CarPlay", "音乐播放器音频效果 iPhone", "reverb delay distortion compressor crossfeed iOS", "交叉馈送耳机 iOS", "音量标准化 iPhone", "响度归一化音乐播放器", "EBU R128 归一化 iOS", "replay gain 替代方案 iPhone", "10 段均衡器 iPhone", "图形均衡器 iOS 应用", "均衡器预设导入导出", "FLAC 播放器 iPhone", "Ogg Vorbis 播放器 iOS", "无损音乐播放器 iPhone 2026", "AVAudioEngine 音乐播放器", "CarPlay 音乐播放器 iPhone", "Now Playing 锁屏准确性", "云音乐播放器 iOS 2026"]
tags: ["Evermusic", "Evermusic 8.7", "无缝播放", "音频效果", "混响", "延迟", "失真", "压缩器", "交叉馈送", "音量标准化", "EBU R128", "均衡器", "FLAC", "Ogg Vorbis", "CarPlay", "Now Playing", "Liquid Glass", "新功能"]
cascade:
  type: docs
authors:
  - name: "Artem Meleshko"
    link: "https://www.linkedin.com/in/artem-meleshko/"
    image: "/images/about/artem-meleshko-founder-everappz.webp"
---

{{< ls-author-byline >}}

**要点速览：** [Evermusic 8.7](/products/evermusic) 是一次面向 iPhone、iPad 和 Mac 的音质更新。它带来了**真正的无缝播放**（曲目之间没有停顿、咔哒声或滴答声）、一整套**录音棚级音频效果**——Reverb、Delay、Distortion、Compressor 和 Crossfeed——以及**EBU R128 音量标准化**，无需 ReplayGain 标签即可让歌曲之间的响度保持一致。**10 段均衡器**经过重新设计，配有新滑块、更快的预设切换、可导入导出的自定义预设，以及更好的横屏和 iPad 布局。在底层，一个**重建的 AVAudioEngine 流式引擎**提升了可靠性和格式支持，包括 **FLAC** 和 **Ogg Vorbis**。**CarPlay** 和 **Now Playing** 在锁屏、车内以及通过耳机遥控时都更快、更准确。

---

## 大家好！

Evermusic 8.7 现已可供下载。这次更新的核心，就是你的音乐*听起来*如何。我们重建了播放引擎以实现真正的无缝播放，加入了一套录音棚级的音频效果，引入了响度归一化，并从滑块开始彻底重新设计了均衡器。这一切都包裹在 Apple 全新的 **Liquid Glass** 设计之中。

[从 App Store 下载 Evermusic 8.7](https://apps.apple.com/app/evermusic-offline-music-player/id885367198)，或从你现有的版本更新。Evermusic 可免费下载，并提供可选的应用内升级。

## 真正的无缝播放

无缝播放意味着两首曲目之间的静音消失了。没有停顿、没有咔哒声、没有滴答声——当前歌曲直接流入下一首。它对那些被设计成一个整体来聆听的音乐最为重要：**现场录音、DJ 混音、古典作品和概念专辑**，其中一首曲目直接淡入到另一首。

下面是技术上的变化。Evermusic 的音频引擎同时保持两首曲目处于运行状态：你正在听的那一首和队列中的下一首。当前曲目播放时，下一首已经在后台被**获取、解码并预先缓冲**。当当前曲目到达结尾时，引擎会**在播放器内部、而非在音频流内部**交接给下一首。输出渲染循环持续从连续的环形缓冲区取出音频采样，从不停止，因此听众永远听不到边界。切换发生在采样之间，这正是没有可闻间隙的原因。

无论文件在你的设备上、云端还是媒体服务器上，其工作方式都相同——对于远程来源，预缓冲只是稍微提早开始。

## 录音棚级音频效果

Evermusic 8.7 新增了五种可叠加在音乐之上的实时音频效果。每一种都作为播放引擎中的原生音频处理节点运行，因此它适用于你播放的所有内容——本地文件、云端流和网络电台皆可——且不重新编码。

每种效果都随附一个**精选的预设库**，让你一键获得出色的声音，而 Evermusic 会跨会话**记住你确切的设置**。调整任何控件，效果都会切换为**手动**状态，因此你始终知道自己何时偏离了预设。

### Reverb

增添空间感，从紧凑的房间到大教堂。基于 Apple `AVAudioUnitReverb` 构建，它提供 **13 种空间预设**（Small Room、Medium Hall、Plate、Cathedral 等）以及从 0 到 100% 的**干湿混合**控件，让你决定要增添多少空间感。

### Delay（回声）

带有 **10 种预设** 的经典回声——Slapback、Tape Echo、Dub、Ambient 等。你可以设定**延迟时间**（最长 2 秒）、**反馈**（重复次数）、用于温暖化重复声的**低通截止**，以及**干湿混合**。

### Distortion

从微妙的颗粒感到彻底的低保真破坏，由 `AVAudioUnitDistortion` 驱动，配有 **22 种特色预设**（Bit Brush、Cellphone Concert、Radio Tower 等）、一个**前置增益**驱动控件，以及干湿混合，让你把效果重新混回干净信号。

### Compressor

一个动态处理器（Apple `AUDynamicsProcessor`），可拉平响与轻的段落。它提供完整的专业控件集——**阈值、比率/余量、起音、释音、扩展和补偿增益**——并配有针对真实场景调校的 **10 种预设**：其中包括 Voice / Podcast、Late Night、Movie Dialog、Streaming Match 和 Maximum Loudness。

### Crossfeed

交叉馈送通过把一点左声道混入右声道、反之亦然，使耳机聆听更自然，就像你的耳朵听到真实音箱那样。它基于著名的 **Bauer stereophonic-to-binaural (bs2b)** 算法构建，可控制**交叉馈送量**和**截止频率**，并配有 **6 种预设**，包括发烧友最爱的 *Chu Moy* 和 *Jan Meier* 设置。它对 20 世纪 60 和 70 年代较老的硬声像立体声混音尤其有效。

## 音量标准化

有没有做过这样的播放列表：一首曲目震耳欲聋，下一首却轻如耳语？音量标准化解决了这个问题。Evermusic 8.7 采用 **EBU R128 响度测量**（与广播及流媒体服务所用的 ITU-R BS.1770 标准相同）来测量每首曲目真实的感知响度，并将其温和地引向一个一致的目标。

与 ReplayGain 不同，它**无需**在文件中包含任何标签，也**不会**修改你的音频。它对你播放的一切实时工作，包括云端流和现场电台，并在你拖动进度或切换曲目时干净地重置。

四个预设涵盖常见情形：

- **Light** — 温和拉平（目标 −20 LUFS）。
- **Standard** — 默认，流媒体式响度（目标 −16 LUFS，对轻的曲目最高提升 +12 dB）。
- **Strong** — 面向非常混杂的曲库的激进匹配（目标 −14 LUFS）。
- **Night** — 更安静、更一致，适合低音量的傍晚聆听（目标 −23 LUFS）。

你再也不必在歌曲之间去够音量键了。

## 全新设计的均衡器

Evermusic 的 **10 段图形均衡器** 迎来了彻底重新设计。这些频段覆盖 **32 Hz 到 16 kHz**（32、64、125、250、500 Hz，1、2、4、8、16 kHz），每个频段均可在 **−12 dB 到 +12 dB** 之间以精细的 0.1 dB 步进调节，并配有 −24 dB 到 +24 dB 的**前置放大**，以防提升时削波。

8.7 中的新变化：

- **全新滑块** — 精确、灵敏的控件，采用原生 iOS 26 系统滑块外观和 **Liquid Glass** 材质。
- **更快、更顺滑的预设切换** — 即时在预设之间跳转，竖屏采用重新设计的水平预设栏，横屏采用垂直预设列。
- **横屏和 iPad 上更好的布局** — 滑块和预设选择器会重新排布以利用额外的宽度，而不是挤在手机大小的一列里。
- **自定义预设** — 创建并保存你自己的曲线，重新排序，并将预设**导入和导出**为 `.eqp` 文件，以在设备之间迁移或分享。

均衡器在引擎中原生运行（`AVAudioUnitEQ`），因此它适用于每一种来源，并在支持的情况下也可通过 AirPlay、Chromecast 和 CarPlay 工作。

## 重建的播放引擎

在底层，Evermusic 8.7 运行在一个**重建的流式引擎**上，它基于 Apple `AVAudioEngine` 并配有自定义渲染管线。正是它让无缝交接、效果链和均衡器成为可能，也让日常播放更加可靠。

- **改进的格式支持** — 包括 **FLAC**（通过 Core Audio）和 **Ogg Vorbis**（通过 `libvorbisfile`），以及 MP3、AAC、Apple Lossless (ALAC)、WAV、AIFF、AC-3、CAF 等。
- **更智能的缓冲** — 一个自适应的预缓冲会随你的连接伸缩，配合一个持续为输出供料的环形缓冲区，让短暂的网络卡顿不至于变成断音。
- **自动恢复** — 一个重新缓冲状态机以及带退避的重试逻辑，会在信号微弱的瞬间过后干净地恢复播放，而不是停止曲目。
- **更少的中断** — 同一个引擎驱动本地文件、云端流、媒体服务器和网络电台，因此各处行为一致。

## Now Playing 与 CarPlay

那些你在聆听时真正会看的界面——**锁屏**、**CarPlay** 以及你车上或耳机上的遥控按钮——在 8.7 中更准确、更快。

- **更准确的 Now Playing 信息。** Evermusic 在发布前会在锁保护下捕获播放器的状态，因此标题、已播时间、时长和播放/暂停状态在锁屏或车内永远不会彼此矛盾。缓冲和加载状态现在能被正确报告，而不再在曲目仍在获取时显示"正在播放"。
- **可靠的遥控控制。** 播放、暂停、下一首、上一首、拖动、跳过、随机、循环和播放速率，都能从耳机按钮、车载控制和锁屏一致地响应，由 `MPRemoteCommandCenter` 驱动。
- **更快的 CarPlay 封面。** 专辑封面现在在长列表中的加载速度快了数倍（批处理节奏从 1.0 秒缩短到 0.25 秒，首个可见界面立即加载），并且现在会出现在此前不显示封面的 iOS 26 CarPlay 紧凑列表行中。
- **CarPlay 排序与稳定性修复。** 大型曲库上的排序更快，并针对滚动长列表时的边缘情况崩溃做了加固。
- **限流的元数据更新。** Now Playing 和遥控命令的更新经过限流，使快速变化不再淹没系统，从而让锁屏和 CarPlay 控件保持响应。

## 其他改进

- 全应用范围的 **Liquid Glass 设计** 优化——半透明表面、更顺滑的动画，以及 iOS、iPadOS 和 macOS 上更精致的控件。
- **全新主屏幕小组件**，采用改进的更新逻辑，让它们保持同步而不额外耗电。
- 针对近期 iOS 版本的修复。
- 多种语言的本地化修复。
- 基于你们的邮件和 App Store 评价做出的许多较小改进。

## 这次更新为何重要

Evermusic 8.7 围绕一个理念打造：**你的音乐应当在任何来源上都呈现最佳听感。**

1. **整张专辑，如其所愿。** 真正的无缝播放意味着现场 set、DJ 混音和概念专辑终于能以艺术家母带时的方式播放。
2. **口袋里的录音棚。** Reverb、Delay、Distortion、Compressor、Crossfeed、全新设计的均衡器和响度归一化，让你对自己的声音拥有真正的掌控，而不只是一个开关。
3. **随处一致的体验。** 本地文件、云盘、媒体服务器和网络电台都经由同一个重建的引擎运行，还有准确的 Now Playing 和更快的 CarPlay 锦上添花。

## 获取 Evermusic 8.7

[**从 App Store 下载 Evermusic**](https://apps.apple.com/app/evermusic-offline-music-player/id885367198)，或在 App Store 中更新。Evermusic 可免费下载，并为高级功能提供可选的应用内升级。

如果你喜欢这款应用，请在 App Store 上留下评分——这真的很有帮助。有反馈或遇到问题？请发邮件到 **support@everappz.com**。我们会阅读每一条消息。

## 常见问题

{{% ls-details title="Evermusic 8.7 有哪些新功能？" closed="true" %}}
Evermusic 8.7 新增真正的无缝播放、五种录音棚级音频效果（Reverb、Delay、Distortion、Compressor 和 Crossfeed）、EBU R128 音量标准化、带自定义预设和导入/导出的全新 10 段均衡器、重建的 AVAudioEngine 流式引擎（格式支持改进，包括 FLAC 和 Ogg Vorbis）、更快更准确的 CarPlay 和 Now Playing、Liquid Glass 设计更新、焕新的主屏幕小组件，以及错误和本地化修复。
{{% /ls-details %}}

{{% ls-details title="Evermusic 有真正的无缝播放吗？" closed="true" %}}
有。从 Evermusic 8.7 起，播放真正做到无缝：曲目之间没有停顿、咔哒声或滴答声。引擎在当前曲目播放时预先缓冲并解码下一首，并在连续的环形缓冲区上于音频采样之间完成交接，因此切换不可闻。它适用于本地文件、云端流和媒体服务器，非常适合现场专辑、DJ 混音和概念专辑。
{{% /ls-details %}}

{{% ls-details title="Evermusic 8.7 包含哪些音频效果？" closed="true" %}}
五种实时效果：**Reverb**（13 种空间预设，干湿混合）、**Delay/Echo**（10 种预设，含延迟时间、反馈、低通和混合）、**Distortion**（22 种特色预设，含前置增益和混合）、**Compressor**（一个完整的动态处理器，含阈值、比率、起音、释音、扩展和补偿增益，外加 10 种预设），以及**Crossfeed**（Bauer bs2b 耳机交叉馈送，含馈送量和截止控件及 6 种预设）。每种效果都随附精选预设，你的自定义设置会跨会话被记住。
{{% /ls-details %}}

{{% ls-details title="什么是交叉馈送，我为什么要用它？" closed="true" %}}
交叉馈送会将每个立体声声道经过滤波的一小部分混入另一个声道，就像你的耳朵在房间里自然听到真实音箱那样。在耳机上，这会减轻硬声像录音那种夸张的"在脑袋里"的分离感，让长时间聆听更舒适。Evermusic 采用著名的 Bauer stereophonic-to-binaural (bs2b) 算法，并包含 Chu Moy 和 Jan Meier 等预设。它对 20 世纪 60 和 70 年代较老的立体声混音尤其有效。
{{% /ls-details %}}

{{% ls-details title="Evermusic 中的音量标准化如何工作？" closed="true" %}}
Evermusic 8.7 使用 EBU R128 标准（ITU-R BS.1770）实时测量每首曲目的感知响度，并温和地将电平调向一个一致的目标，使曲目之间不会在音量上跳变。它无需 ReplayGain 标签，也不会改动你的文件。共有四个预设——Light（−20 LUFS）、Standard（−16 LUFS）、Strong（−14 LUFS）和 Night（−23 LUFS）——归一化会在你拖动进度或切换曲目时干净地重置。
{{% /ls-details %}}

{{% ls-details title="Evermusic 的音量标准化和 ReplayGain 是一回事吗？" closed="true" %}}
它实现相同的目标——曲目之间响度一致——但工作方式不同。ReplayGain 依赖存储在文件内部的响度标签。Evermusic 的归一化器使用 EBU R128 实时测量响度，因此它对任何来源都有效，包括云端流和网络电台，即使文件完全没有标签也可以。
{{% /ls-details %}}

{{% ls-details title="Evermusic 的均衡器有多少个频段，我能创建自己的预设吗？" closed="true" %}}
Evermusic 均衡器是一个覆盖 32 Hz 到 16 kHz 的 10 段图形均衡器，每个频段可在 −12 dB 到 +12 dB 之间以 0.1 dB 步进调节，并配有 −24 dB 到 +24 dB 的前置放大。它包含内置预设，允许你创建并保存自定义预设，并支持将预设导入和导出为 .eqp 文件，以便在设备之间迁移或分享。
{{% /ls-details %}}

{{% ls-details title="Evermusic 8.7 的均衡器有什么变化？" closed="true" %}}
均衡器经过重新设计，配有全新、更精确的滑块，采用 iOS 26 系统滑块和 Liquid Glass 外观，预设切换更快更顺滑，并在横屏和 iPad 上有更好的布局（竖屏为水平预设栏，横屏为垂直预设列）。支持自定义预设和 .eqp 导入/导出。
{{% /ls-details %}}

{{% ls-details title="Evermusic 8.7 支持 FLAC 和 Ogg Vorbis 吗？" closed="true" %}}
支持。重建的引擎可播放 FLAC（通过 Core Audio）和 Ogg Vorbis（通过 libvorbisfile），以及 MP3、AAC、Apple Lossless (ALAC)、WAV、AIFF、AC-3、CAF 等，来源可以是本地文件、云盘和媒体服务器。
{{% /ls-details %}}

{{% ls-details title="CarPlay 和锁屏上有哪些改进？" closed="true" %}}
CarPlay 专辑封面在长列表中的加载速度快了数倍，并且现在会出现在此前不显示封面的 iOS 26 紧凑列表行中。锁屏和 CarPlay 上的 Now Playing 信息更准确——标题、已播时间、时长和播放/暂停状态被一起捕获，因此不会彼此矛盾，缓冲状态也能被正确报告。遥控控制（播放、暂停、下一首、上一首、拖动、随机、循环、速率）能从耳机和车内可靠响应，大型曲库上的 CarPlay 排序也更快。
{{% /ls-details %}}

{{% ls-details title="音频效果和均衡器在云端流式播放和 CarPlay 下有效吗？" closed="true" %}}
有效。效果、均衡器和音量标准化都在播放引擎内部原生运行，因此它们适用于 Evermusic 播放的所有内容——本地文件、云盘、媒体服务器和网络电台——并在 CarPlay 播放期间持续工作，在支持的情况下也可通过 AirPlay 和 Chromecast 工作。
{{% /ls-details %}}

{{% ls-details title="Evermusic 8.7 更新是免费的吗，它支持哪些设备？" closed="true" %}}
是的。Evermusic 可从 App Store 免费下载，8.7 对现有用户是免费更新，并为高级功能提供可选的应用内升级。它可在 iPhone、iPad 和 Mac 上运行。CarPlay 需要一辆兼容 CarPlay 的车辆或主机。
{{% /ls-details %}}
