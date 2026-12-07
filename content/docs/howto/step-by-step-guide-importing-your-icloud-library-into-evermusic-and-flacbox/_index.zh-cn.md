---
title: "分步指南：将 iCloud 资料库导入 Evermusic 和 Flacbox"
description: "了解如何在 Evermusic 和 Flacbox 中同步和流式传输 iCloud 音乐资料库。本指南介绍了流式传输、元数据读取和离线同步的最佳实践。"
date: 2024-11-14
readingTime: 7
tags: ["音乐", "云", "流媒体", "同步", "icloud", "资料库"]
keywords: ["导入 iCloud 音乐 Evermusic", "Flacbox iCloud 同步", "Evermusic 从 iCloud 流式传输", "音乐资料库 iOS 应用", "Flacbox 元数据读取器", "iCloud 音乐流式传输 iPhone"]
---

{{< ls-author-byline >}}


**摘要：** 你可以在 Evermusic 和 Flacbox 中流式传输 iCloud Drive 音乐资料库，无需将文件下载到设备。在应用中连接 iCloud Drive，启用在线音乐同步来构建资料库，配置元数据读取器按艺术家/专辑/流派整理，并可选择启用离线模式下载专辑以便在没有互联网的情况下收听。这些步骤也适用于 Google Drive、Dropbox、OneDrive 和其他支持的云服务。

如何将 iCloud 音乐资料库与 Flacbox 和 Evermusic 同步以实现流畅播放。最近，我们的一位订阅者就一个常见问题联系了 Everappz 支持团队：

> "你好 Flacbox 支持团队，我最近订阅了 Flacbox 一年，但在正确同步 iCloud 中的音乐方面遇到了很大困难。我的 iCloud 中存储了大约 60 张各种原声专辑，我想将它们整合到应用中。然而，导入 Flacbox 资料库的过程似乎并不像我希望的那样顺畅。即使加载一张专辑到应用中也需要非常长的时间。昨天，我花了几个小时尝试不同的方法来高效导入专辑，但没有找到满意的解决方案。我希望能获得任何指导或分步指南，了解如何导入 iCloud 音乐（不在 iPhone 上本地存储）而不会导致过长的加载时间。"

对于许多在 iCloud 中拥有大量音乐资料库的用户来说，将文件整合到 Flacbox 和 Evermusic 中有时会面临挑战，特别是在同步速度和效率方面。如果你遇到了类似的问题，本指南将引导你了解简化导入流程、最小化加载时间和轻松享受音乐的最佳实践。在本指南中，我们将使用 iCloud 存储，但这些步骤也适用于应用支持的任何其他云服务。你将在本指南中看到 Mac 截图，但在 iPhone 上，屏幕和功能位置相同。

## 导入你的 iCloud 资料库

首先打开 [iCloud.com](https://icloud.com) 并创建 Music 文件夹来整理你的资料库。使用电脑操作更简单，因为网站支持拖放。

![iCloud Music 文件夹](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_141e817570c34e6a8c528b65a99a5ba4~mv2.png)

等待所有文件完全上传到 iCloud 后再继续。

![iCloud 上传](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_6f9f363bd64e4ca58190541fcc1ed28e~mv2.png)

打开应用并导航到 **连接** 部分。

![连接部分](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_ccfbcec8308d4974b630bd1a0868dfd4~mv2.png)

点击 **连接云存储**，然后从可用云服务器列表中选择 **iCloud Drive**。

![连接云服务](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_e0db66985abf49d7833fda296772ddb6~mv2.png)

在下一个屏幕上点击 **请选择一个文件夹**，打开系统的“文件”选择器。

![选择文件夹](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_ebeb7ebe890e4a9a876de22fbf445896~mv2.png)

这里的关键步骤是先在左侧面板中选择 **iCloud Drive**，然后导航到上一步创建的 Music 文件夹，并点击 **打开** 确认。请注意，Music 文件夹中的文件带有云朵图标，表示它们存储在 iCloud 服务器上，并未下载到你的设备。这样设置后，我们就可以直接从 iCloud 流式播放音乐，而无需下载。

![选择 iCloud Drive](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_944006734b3f43608c2deb24c56cd9d4~mv2.png)

云文件夹添加到应用后，会出现在 **连接** 部分。点击它即可查看文件夹内容，并浏览其中的子文件夹和文件。使用选项菜单可以重命名、移动或删除已连接 iCloud Drive 文件夹中的文件。

![连接](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_36f1e02d522b4140aa2ecc00e4068387~mv2.png)

要播放存储在云端的音频文件，只需点击已连接云文件夹中的任意文件，即可启动音频播放器。应用会流式播放该文件，而不会将其下载到你的设备。

![音频播放器](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_27d2d6ec37c648fdb7e84e82d52eb38b~mv2.png)

如果你想将文件添加到音乐资料库，并按艺术家、专辑或流派标签整理曲目，请打开 **资料库** 屏幕。点击右上角的 **更多操作** 按钮并选择 **设置**，进入资料库设置。

![音乐资料库设置](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_cb6d59b3af5e466f9875f67199c5df94~mv2.png)

资料库设置屏幕中有多个选项。现在先关注 **扫描云存储**。

![在线音乐同步](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_cc7a80af9d394d57979549b0a5b9c91d~mv2.png)

点击 **扫描云存储** 进入下一个屏幕。首先，通过 **扫描云存储** 开关启用此功能。在 iPhone 上，你还可以选择同步使用的网络类型：仅 **Wi-Fi** 或 **Wi-Fi 与移动数据**。

![网络类型](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_a5dbaba46cf94db39cea44d0ab0a32e8~mv2.png)

在 **云文件夹** 部分，点击 **选择...** 开始选择文件夹。选择文件夹后，应用会扫描文件夹内容，找到的所有音频文件都会出现在 **资料库** 中。应用只会创建指向云服务器上媒体文件的链接。

![已同步的在线文件夹](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_c5e098f807574914a650ac637bad3b45~mv2.png)

现在，点击已连接的 iCloud 服务器并选择音乐文件夹。点击 **完成** 确认你的选择。

![选择音乐文件夹](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_dc162bbb32764b359da4789fdb98294d~mv2.png)

应用将开始扫描你选择的文件夹，找到的所有文件都会出现在你的音乐资料库中。你还可以设置时间间隔，控制应用检查云服务器更新的频率。

启用 **后台扫描** 后，应用即使在后台运行也会继续扫描。我们建议启用此功能以加快进程；但请注意，如果应用在后台耗电过多，iOS 可能会将其关闭。

要加快扫描速度，请启用后台扫描并开始播放音频，因为在后台播放音频可以防止 iOS/macOS 系统卸载应用。你也可以在同步过程中让应用保持打开状态。

点击 **开始扫描** 开始扫描，并在此屏幕底部查看同步进度。

在线同步就介绍到这里，我们继续下一步。

## 元数据读取

另一个重要的过程是元数据同步。此过程会为添加到音乐资料库的曲目加载元数据，让应用可以根据元数据标签中的信息按艺术家、专辑和流派对曲目进行分组。

要进行配置，请前往 **资料库** 设置屏幕，点击 **元数据扫描** 更新设置。

![元数据读取](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_a74acfe948934fa48913bfcd8450b3ab~mv2.png)

**阅读模式：** 在 **阅读模式** 部分中，可以任意组合开启以下三个选项：

- **当前歌曲**：应用只读取当前正在播放的歌曲的元数据。如果你的网络连接较慢，请使用此选项，以免元数据读取器向云服务器发送大量请求而导致播放中断。
- **播放队列**：应用会读取音频播放器队列中所有歌曲的元数据。
- **资料库**：应用会读取音乐资料库中所有歌曲的元数据。

如果三个选项全部关闭，元数据读取器将被停用，并显示文件名而非音频标签中的数据。

**元数据读取速度**：你可以调整元数据读取速度以更快地加载数据，但请注意这可能会消耗更多电量。此选项仅在 Mac 上可用。如果你想更快地更新音乐资料库的元数据，可以考虑使用 Mac 版应用，然后通过应用设置中的数据备份/恢复功能，将音乐资料库从桌面版转移到 iOS 版。

**重要的是**，元数据读取器只会更新音乐资料库中的元数据，不会更改存储在云账户或本地存储中的文件。如果你想编辑音频文件的元数据，可以使用内置的标签编辑器，在选项菜单中通过相应的操作即可打开。

当 **后台扫描** 开关打开时，元数据读取器会在后台模式下工作。但是，如果应用在音频播放期间耗电过多，iOS 系统可能会将其挂起。要加快元数据读取速度，请将 iOS 设备连接到充电器，开始播放音频以让应用在后台保持活跃，并启用后台元数据读取。或者，你也可以让应用保持打开状态，并在应用的 **设置 → 窗口** 菜单中开启 **防止屏幕锁定**。这会停用自动锁定计时器，让应用持续保持活跃。

**重要的是**，如果你的音乐收藏量很大，建议使用桌面版应用进行元数据同步。之后，你可以使用应用设置中的数据备份和恢复功能，将已同步的音乐资料库从桌面版转移过来。

启用 **规范元数据的编码** 后，应用会自动规范音乐资料库中所有歌曲的元数据编码。这可以修复编码损坏的问题（例如在 Windows PC 上编辑文件后出现的问题），并防止在播放曲目或将曲目添加到资料库时显示错误的信息。

**重新加载元数据** 操作会将音乐资料库中的所有文件标记为缺少元数据，从而触发元数据读取器刷新资料库中每个文件的元数据。

点击 **开始元数据扫描** 启动元数据读取器。操作进度将显示在下方。

## 离线音乐同步

如果你之后决定让某些专辑在应用中可离线使用，有两种方式：

1. 使用 **下载** 操作，将整个文件夹的内容下载到你的设备。
2. 使用更高级的 **离线模式**。启用离线模式后，应用会定期检查云文件夹是否有变化，如果发现新文件，会自动将缺少的文件下载到你的设备。

要为文件夹启用离线模式，请点击 **更多操作** 按钮并选择 **启用离线模式** 菜单项。

![启用离线模式](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_f77314386cab41349e0140311515f9f1~mv2.png)

应用会将所选文件夹添加到传输队列。你可以在“设置 - 文件管理器 - 文件传输任务”中查看队列。

![传输队列](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_12c26a5496ad480caccff79914de7289~mv2.png)

所有已下载的文件都会出现在 **本地文件 - 离线文件夹** 部分。当你更改云服务器上的在线文件夹（例如添加、删除或更新文件）时，应用会检查更新，并同步设备上该文件夹的本地副本。

现在，打开 **设置 > 文件管理器**，在 **离线文件夹** 部分点击 **已同步的离线文件夹**。

在 **已同步的离线文件夹** 屏幕上，你可以：

- 手动开始离线文件夹同步
- 在所在文件夹中显示离线文件夹
- 为此文件夹停用离线模式（这会从你的设备中删除这些文件的所有本地副本）

![已同步的离线文件夹](/docs/howto/step-by-step-guide-importing-your-icloud-library-into-evermusic-and-flacbox/21260c_bb941f44ec994437a05fc3bcdd121c91~mv2.png)

**同步间隔：** 在同一个 **设置 > 文件管理器** 屏幕中，你可以设置应用检查离线文件夹是否有修改的时间间隔。

**开始扫描**（位于 **设置 > 资料库 > 扫描本地存储**）：此选项会扫描应用 Documents 目录中的所有本地文件夹，查找支持的音频文件。所有这些本地文件都会无缝添加到你的音乐资料库。请注意，存储在此应用之外的本地文件必须手动添加到音乐资料库，因为 iOS/macOS 的安全限制不允许应用访问其 Documents 目录之外的文件。

**重要：** 建议定期启动离线音乐同步，让音乐资料库与你的本地文件保持同步。

今天就到这里！希望本指南能帮助你配置云服务器与设备之间的同步。

## 常见问题

{{% ls-details title="我可以不下载文件到 iPhone 就流式播放 iCloud 音乐吗？" closed="true" %}}
可以。在 Evermusic 或 Flacbox 中连接 iCloud Drive 并使用扫描云存储后，应用会创建指向云文件的链接，并按需流式播放。除非你明确启用离线模式，否则文件不会被下载。
{{% /ls-details %}}

{{% ls-details title="为什么在 Flacbox 或 Evermusic 中导入 iCloud 音乐很慢？" closed="true" %}}
导入缓慢通常是因为通过移动网络连接读取大型资料库的元数据。请启用后台扫描，开始播放音频以让应用保持活跃，并考虑使用 Mac 版完成大型收藏的首次同步。
{{% /ls-details %}}

{{% ls-details title="本指南适用于 iCloud 以外的云服务吗？" closed="true" %}}
适用。相同的步骤也适用于 Google Drive、Dropbox、OneDrive、SMB、WebDAV，以及 Evermusic 和 Flacbox 支持的所有其他云服务。
{{% /ls-details %}}

{{% ls-details title="如何将音乐资料库从 Mac 转移到 iPhone？" closed="true" %}}
使用应用设置中的数据备份/恢复功能。先在 Mac 版上同步并读取元数据，创建备份，然后在 iOS 版上恢复。这是在 iPhone 上设置大型资料库最快的方法。
{{% /ls-details %}}

{{% ls-details title="元数据读取器会更改我的原始音频文件吗？" closed="true" %}}
不会。元数据读取器只会更新音乐资料库中的显示信息，不会修改存储在云账户或设备上的文件。要编辑文件标签，请使用内置的标签编辑器。
{{% /ls-details %}}

{{% ls-details title="如何让专辑可离线使用？" closed="true" %}}
使用离线模式功能。在任意云文件夹上点击更多操作，然后选择启用离线模式。应用会下载所有文件，并自动保持与云端版本同步。
{{% /ls-details %}}
