# RideTube 日本語タイトル版 (0.7.5)

RideTube 0.7.4 (JustAnotherPU/ridetube) に日本語グリフアトラスを追加した版です。
YouTubeの日本語タイトル（かな・漢字）が欠落せずに表示されるはずです。
**実車未検証**です。

## 背景・方式

RideTubeはCarTVと同じkit方式（プリベイク済みグリフアトラスJSON）でした。
同梱アトラスは cjk（771字）/ cjk-titles（6,891字、Noto Sans SC）/
korean（2,557字）で、かなは0文字。これが日本語タイトル欠落の原因です。

CarTV日本語化（`~/workspace/bmw-cartv-japanese/`）で生成した日本語アトラス
（Noto Sans CJK JP、OFL-1.1、4,019字: かな全て＋JIS第1水準漢字2,965字等、
24px 1024x2424 / 30px 1024x3702）をそのまま流用し、`kit/fonts.js` の
アトラス選択にCarTV版と同じ分岐を追加しました。

- かなを含む文字列 → japaneseアトラス
- 漢字のみの文字列 → 欠落が最も少ないアトラス（日本語→japanese、簡体字→cjk-titles）
- 韓国語・キリル文字・ラテン文字は従来どおり

上流パッケージへの直接パッチ方式です（ソースからの再ビルドではありません）。
変更は fonts.js / app-spec.json / package.json / npm-shrinkwrap.json の
バージョン表記（0.7.4→0.7.5）と、japanese.json / OFL-NotoSansJP.txt の追加のみ。
サービス側 jap-ridetube-d は上流0.5.15のまま変更なし。

## 中身

- `mgu-repo/ridetube-ja/catalog.json` — MGU Store用カタログ
  （依存の閉包のため jap-ridetube-d 0.5.15 と jap-node22 22.23.4 の項目も
  上流URLで含む。mgu-render / mgu-inputgate / mgu-deploy / mgu-python は
  公式Storeソース側の前提）
- `mgu-repo/ridetube-ja/jap_ridetube@0.7.5.tgz` — アプリ本体
- `mgu-repo/ridetube-ja/jap_ridetube.png` — アイコン（上流のまま）
- `source-changes/` — 変更・追加ファイル（再現用）

## 公開手順（未実施）

GitHubトークンがcartv-ja限定のため、こちらでは公開していません。

1. 新規リポジトリ `PierreEmma/ridetube-ja` を作成
2. Releaseを作成し、tagを `catalog` にする
3. 以下をアップロードする
   - `catalog.json`
   - `jap_ridetube@0.7.5.tgz`
   - `jap_ridetube.png`
4. 車のMGU Store → Sourcesに `PierreEmma/ridetube-ja` を追加して更新
   （上流JustAnotherPU/ridetubeソースが有効だと、将来上流が0.7.5以降を
   出したときにそちらへ更新され日本語アトラスが消える点に注意）

USBで入れる場合は `mgu-repo` フォルダをUSBルートにコピーし、
Store → USBページからインストール（実車未検証）。

## 検証済み（PC上）

- 上流catalog/パッケージのsha256がcatalog記載と一致
- fonts.js 構文チェック（node --check）通過
- サンプル日本語タイトル3題とも全文字がjapaneseアトラスに存在（欠落0）
- catalog.json の size/sha256/iconSha256 が実ファイルと一致
- パッケージ内 app-spec.json の version が 0.7.5

## 実車未検証

- Store/USBからの更新インストール自体
- 一覧・再生画面での実際の見え方（30pxアトラスを大きな要求サイズで
  拡大表示する箇所はやや甘くなる可能性）
- GPUアトラス共有テクスチャへの収まり（CarTV版と同一アトラスのため
  同等の見込みだが、RideTube側の他アトラスとの競合は未確認）
- JIS第2水準の漢字は依然欠落する

## 実車確認 (2026-12-27)

RideTube 0.7.5 (日本語アトラス入り) を BMW F44 (iDrive 7) 実車に導入し、日本語表示と動作を確認済み。

注意: 公式 RideTube ソースが残っていると同一ID競合で本カタログ版が表示・更新できない場合があります。公式ソースは Sources 一覧から完全に削除してください。
