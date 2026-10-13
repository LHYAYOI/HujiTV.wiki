# Toon デザイナー向けガイド

Unityの実際のUIと、Ghostモデルの描画比較で使い方を説明します

普段の調整は「ベース画像」「ベース色」「影の色」「影になる範囲」「境界の柔らかさ」「ツヤの強さ」から始めます。Normal・AO・材質画像がなくても、色と数値だけで使えます

| 元の画像を使う | 画像なし・色で調整 | 輪郭線を追加する |
| :---: | :---: | :---: |
| <a href="https://github.com/user-attachments/assets/ee28a872-326b-45f4-9ea0-46cbb361d33c"><img src="https://github.com/user-attachments/assets/ee28a872-326b-45f4-9ea0-46cbb361d33c" width="220" alt="元の画像を使う"></a> | <a href="https://github.com/user-attachments/assets/a678f6e1-60a5-46ec-8d39-8d4a48675f41"><img src="https://github.com/user-attachments/assets/a678f6e1-60a5-46ec-8d39-8d4a48675f41" width="220" alt="画像なし・色で調整"></a> | <a href="https://github.com/user-attachments/assets/e42299b0-988b-426c-96c7-dadabe847c90"><img src="https://github.com/user-attachments/assets/e42299b0-988b-426c-96c7-dadabe847c90" width="220" alt="輪郭線を追加する"></a> |




## 読む順番

| 文書 | 内容 | 章番号 |
| --- | --- | --- |
| [01 基本操作](https://github.com/LHYAYOI/HujiTV/wiki/%E5%9F%BA%E6%9C%AC%E6%93%8D%E4%BD%9C) | 見本Materialの複製、基本6項目、資料の使い方 | 01〜04 |
| [02 色とセル陰影](https://github.com/LHYAYOI/HujiTV/wiki/%E8%89%B2%E3%81%A8%E3%82%BB%E3%83%AB%E9%99%B0%E5%BD%B1) | 画像・地色、影の範囲・色・柔らかさ、陰影方式、Ramp | 05〜10 |
| [03 ツヤと材質](https://github.com/LHYAYOI/HujiTV/wiki/%E3%83%84%E3%83%A4%E3%81%A8%E6%9D%90%E8%B3%AA) | ツヤ、AO、粗さ・金属度、材質の見本、任意の画像 | 11〜15 |
| [04 輪郭・照明・画像規格](https://github.com/LHYAYOI/HujiTV/wiki/%E8%BC%AA%E9%83%AD%E3%83%BB%E7%85%A7%E6%98%8E%E3%83%BB%E7%94%BB%E5%83%8F%E8%A6%8F%E6%A0%BC) | リム・輪郭線、昼・室内・逆光、発光・Fog・切り抜き、画像の規格 | 16〜19 |
| [05 実装とチーム運用](06-team-and-variants.md) | Variant、調整手順、困ったときの確認順、詳細UI | 24〜28 |

章番号は、作成済みPDF版のページ番号と対応しています。比較画像の上に変更した数値を記載しています。画像をクリックすると、画像ファイルを開いて拡大できます。


## 対象と画像の出典

- Shader：`Team/Toon`。Unity 6000.3.23f1 / URP 17.3 / Forward・Forward+向け
- 比較画像：ユーザー指定の`ghost_mdl_anim_tex.unitypackage`を取り込み、Unityで実際に描画して撮影
- UI画像：Unity内の撮影用ウィンドウで、製品と同じShaderGUIを表示。上部のタブは撮影補助用で、通常のMaterial Inspectorにはありません。確認Sceneの画像は実際のPlay画面です
- 前髪越し表示の茶色い板は、前髪を模したテスト遮蔽物です

単体パラメーター比較は800×800、正投影Camera、ポスト処理なし。体と手を変更し、瞳の元画像を保持しています。画像なしでは、元の画像に描かれた口や目の黒い部分も地色になります。

共通の開始値は、ベース色RGB=(0.48, 0.76, 0.92)、影範囲0.1、影境界0.035、ツヤ0、金属度0、粗さ0.5、AO1。昼の主光源は回転40°/-35°・強さ1.3、ライト色と高強度の影響は0です。各比較では該当項目を変更しています。材質プリセット・照明比較・専用機能では、それぞれの設定を適用しています。
