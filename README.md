# 英語学習入力

いつもの日本語入力で、変換候補の横に英訳が出る Windows 用の日本語IMEです。「はし」と入力すると、「橋」には **bridge**、「箸」には **chopsticks** が表示されます。

**[Windows 11 x64 版 v0.2.0 をダウンロード（ZIP）](https://github.com/beru10096067/english-learning-support-input-method-releases/releases/download/v0.2.0/EnglishLearningIME-v0.2.0-Windows-x64.zip)**

[リリースノート・SHA-256](https://github.com/beru10096067/english-learning-support-input-method-releases/releases/tag/v0.2.0)

## 操作プレビュー

[![「学校」に school、「橋」に bridge、「箸」に chopsticks が表示される操作の再現アニメーション](assets/preview.gif)](assets/preview.mp4)

プレビュー版の操作を再現したアニメーションです。[MP4で開く](assets/preview.mp4)

## インストールと使い方

1. ZIPを展開し、同梱の `WINDOWS-CHECK.md` に従ってハッシュを確認します。
2. `EnglishLearningIME-x64.msi` を起動します。インストーラーは未署名です。
3. Windowsの入力法一覧で「英語学習入力」を選びます。「がっこう」と入力して Space を押すと「学校」と **school** が表示され、Enter で日本語を確定できます。

設定で英語を直接入力する機能を有効にすると、辞書に収録された英語候補を選んで確定できます。英訳の検索と変換補助はPC内で動作します。

## 動作条件

- Windows 11 x64
- ローカル変換モデルを使う場合は AVX2、FMA、F16C 対応のCPU
