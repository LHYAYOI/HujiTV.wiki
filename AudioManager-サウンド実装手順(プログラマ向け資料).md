## はじめに
AudioManagerはゲーム開始時に自動生成されるため、**各シーンにAudioManagerを配置する必要はありません。**

AudioManagerは `Resources` フォルダ内の `AudioManager.prefab` を自動で読み込み、ゲーム中に1つだけ生成されます。

## 実装手順

- [1. SoundDataを作成](#1-Sounddataを作成)
- [2. SoundDataのInspector設定](#2-Sounddataのinspector設定)
- [3. AudioManagerのリストに登録](#3-AudioManagerのリストに登録)
- [4. コードからIDを指定して再生](#4-コードからIDを指定して再生)

## 1. SoundDataを作成

サウンドを追加する場合は、まずSoundDataを作成します。

### 作成手順

Projectウィンドウで、右クリック→ Create→ Audio→ SoundDataから`SoundData`を作成します。
<img width="834" height="267" alt="名称未設定-1" src="https://github.com/user-attachments/assets/7a164ae8-c425-4a20-8450-f42837abe8f6" />

作成後、例えば、SE_Jump、BGM_Titleなど、用途が分かる名前を付けます。

## 2. SoundDataのInspector設定

作成した`SoundData`を選択し、Inspectorから各項目を設定します。

<table>
<tr>
    <td rowspan="11" width="35%" valign="top">
        <img width="100%" height="798" alt="スクリーンショット 2026-09-20 195817" src="https://github.com/user-attachments/assets/d79bda44-dcb8-4f53-9cf4-40664c4ccf76" />
    </td>
    <th>変数</th>
    <th>内容</th>
</tr>

<tr>
    <td><code>Id</code></td>
    <td>サウンドを識別するためのID。AudioManagerから再生する際に指定する。</td>
</tr>

<tr>
    <td><code>Clip</code></td>
    <td>再生するAudioClip。ランダム再生を使用しない場合に使用する。</td>
</tr>

<tr>
    <td><code>RandomClips</code></td>
    <td>複数のAudioClipを登録するリスト。登録されている場合、この中から再生時にランダムで1つ選択される。</td>
</tr>

<tr>
    <td><code>Volume</code></td>
    <td>サウンドごとの音量。0～1の範囲で設定する。</td>
</tr>

<tr>
    <td><code>Pitch</code></td>
    <td>サウンドの基本Pitch。-3～3の範囲で設定する。</td>
</tr>

<tr>
    <td><code>PitchVariance</code></td>
    <td>再生時に加えるPitchのランダムな揺らぎ幅。0～0.3の範囲で設定する。</td>
</tr>

<tr>
    <td><code>Loop</code></td>
    <td>サウンドをループ再生するかどうか。</td>
</tr>

<tr>
    <td><code>Delay</code></td>
    <td>再生開始までの遅延時間。秒単位で設定する。</td>
</tr>

<tr>
    <td><code>Cooldown</code></td>
    <td>同じIDのサウンドを再生できるまでの最小間隔。秒単位で設定する。</td>
</tr>

<tr>
    <td><code>SpatialBlend</code></td>
    <td>2D・3D音響の割合。0で2D、1で3D。SEで使用する。</td>
</tr>
</table>

### IDについて

Inspectorで設定したIDがコードからSoundDataを検索するときのキーになります。

例えば、SEの`SoundData`のIDを`Attack`と設定した場合、

`AudioManager.Instance.PlaySE("Attack");`で再生できます。

## 3. AudioManagerのリストに登録

`SoundData`を作成・設定したら、`Resources` フォルダ内にある`AudioManager`のInspectorに登録します。

BGMの`SoundData`はBGMのリストに、SEの`SoundData`はSEのリストにそれぞれ追加します。

<img width="998" height="894" alt="スクリーンショット 2026-09-21 181152" src="https://github.com/user-attachments/assets/61dbb690-3d9e-4bc5-aa51-4c0cb85119e9" />

## 4. コードからIDを指定して再生

登録した`SoundData`は、設定したIDを使って再生します。

<img width="665" height="253" alt="スクリーンショット 2026-09-21 181822" src="https://github.com/user-attachments/assets/f764498e-c5b4-4ddf-96b8-9d69ecc46ff6" />

### 位置を指定してSEを再生

`SoundData`の`Spatial Blend`を3D側に設定すると、指定した位置を音源の発生位置としてSEを再生できます。

<img width="504" height="80" alt="スクリーンショット 2026-09-20 145853" src="https://github.com/user-attachments/assets/00684b8a-0676-48c6-a14c-e5bd10f1ab1b" />


