# FAQ（常見問題）

> 🌐 English version: [FAQ](FAQ)

## 係咪得 MacBook 行？

唔係。**任何 macOS 14 (Sonoma) 支援嘅 Mac** 都 work：MacBook Air / Pro 2018+、iMac 2019+、Mac mini 2018+、iMac Pro、Mac Studio、Mac Pro 2019+。Repo 名係歷史遺留——code 冇用任何 MacBook 特有 API。

## Intel Mac 用唔用得？

用得。分發嘅 DMG 係 universal binary（arm64 + x86_64）。2018 Intel MacBook Pro 行 macOS 14 完全 OK。

## 點解唔上 Mac App Store？

Scene 要控制其他 app 嘅窗口，需要 **Accessibility permission** + **關 App Sandbox**。Mac App Store 唔畀呢個組合。所有認真嘅 macOS window manager（Rectangle、Magnet、Amethyst、yabai）都喺 Store 以外分發。

## 第一次用點解要 right-click → Open？

DMG 係 **ad-hoc signed**——冇用 Apple Developer account 簽 / notarize。macOS Gatekeeper 將冇 sign 嘅 app 標做不可信，直到用戶明確 trust 一次。Right-click → Open 係一次性 trust，之後 launch 唔再問。

Scene 將來拎到 Developer ID 簽證 + notarize 之後，呢個 step 會消失。

## 點解 System Settings 唔 resize 正確？

Apple System Settings.app 有 hard minimum 尺寸，AX `setSize` 低過 minimum 會 silent ignore。Scene 照 set position，所以窗口會去正確 quadrant，但 size 縮唔細。**唔係 Scene bug，係 macOS 限制。** Finder Get Info 同 Calculator 都一樣。

## 點解唔用 HotKey package / KeyboardShortcuts package？

V0.1 嘅 constraint 係 zero external dependency。Carbon `RegisterEventHotKey` 得 ~50 行 direct code，冇 runtime cost。V0.4 做 hotkey 自訂嗰陣會重新考慮——自己整 key-capture UI 比借現成 library 麻煩。

## 點解窗口多過 slot 一定要 minimize（唔可以留返）？

V0.1 spec 記錄嘅設計決定。「唔理佢」會令背景窗口浮喺 grid 之上，破壞「一 click，乾淨」嘅 primary use case。用戶想要返 window 可以 ⌘Tab + Dock restore；留背景 overlay 比用戶體驗差。

## 點解 frontmost → slot 1，唔俾我揀？

揀要摩擦。最近 focus 嘅窗口幾乎一定係用戶想放 primary 嘅嗰個。Menu 同 hotkey trigger 一致：你啱啱 interact 嗰個窗口永遠入 primary slot。

## 可唔可以自訂 show 邊個 layout？

V0.1 唔可以。7 個 preset hard-coded。V0.4 計劃加 per-preset enable/disable + 自訂 hotkey。

## Scene 可唔可以同時喺多個螢幕做 layout？

V0.1：只做滑鼠所在 screen。V0.3 計劃 per-display layout（同時 apply 唔同 preset 喺唔同 mon）。

## Drag-to-swap 點解唔 work？

Defer 去 V0.2。底層 `DragSwapController` 喺 `SceneCore` 入面已經寫好，但 app 層 `AXObserver` bridge 未 wire up。詳情見 [Roadmap-zh-HK](Roadmap-zh-HK)。

## Scene 會用咩 license？

暫時 TBD。現時 code 由 repo owner 原創。加 LICENSE file 之前預設 copyright 適用（保留所有權利），fork-and-redistribute formally 唔 OK。預期目標：MIT 或 Apache-2.0。

## Scene 會唔會傳資料出去？

**零 network call**。`os.Logger` 只寫本機 Console。冇 analytics、冇 crash reporting、冇 update check。

## 點 contribute？

睇 [Contributing-zh-HK](Contributing-zh-HK)。TL;DR：fork → feature branch → PR。Test 要 pass，commit style conventional（`feat`、`fix`、`chore` 等），冇 discuss 過唔好加新 external dep。

## Design doc / spec 喺邊？

V0.1 design 討論喺 repo 嘅 private `docs/superpowers/` 做，open-source 前清走咗（決定 capture 咗落 [Architecture-zh-HK](Architecture-zh-HK) 同呢個 wiki）。新 proposal 開 GitHub Discussion 或 issue。
