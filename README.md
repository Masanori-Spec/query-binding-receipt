# QueryBindingReceipt

[配布ZIPをダウンロード](./QueryBindingReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 比較・検証の記録（配布ZIP内: `verification/README.md`）

**Web API の検索条件を改訂する前に、論理上別の入力が同じクエリに変わらないかを調べる無料オフライン CLI。**

たとえば品目の検索条件に、独立した項目 stock と、オブジェクト filters の中の stock があるとします。後者を form / explode:true に変更すると、どちらから来た "blue" でも文字列 stock=blue になり得ます。両方を指定すると同じキーが二度現れ、最初の値を使う受け手と最後の値を使う受け手で解釈が分かれます。同じ値同士でも供給元の違いは消えません。

QueryBindingReceipt は改訂前後の各値を保持した合成入力の全組合せを実行し、符号化後の文字列、復号後のペア列、複数値、先勝ち、後勝ち、空文字無視後勝ちで区別できる入力を比較します。API に接続せずに、契約改訂で新たに曖昧になる具体的な入力対と、共有されたキーの供給元を確認できます。

## 1. 試す

Python 3.10+（実測 3.12.16 / 3.13.5）の標準ライブラリのみ。インストール、アカウント、API キーは不要です。Windows は python3 を py -3 に置き換えられます。

~~~sh
# 間違いやすい平坦化改訂（終了コード1は意図した保留）
python3 query_binding_receipt.py examples/flattened.json --gate --out review.json
# 区切りカンマと値のカンマの混同
python3 query_binding_receipt.py examples/delimiters.json --gate
# deepObject に名前空間を持たせる案（この合成領域では終了コード0）
python3 query_binding_receipt.py examples/namespaced.json --gate
# 論理的に区別できる非衝突例
python3 query_binding_receipt.py examples/clean.json --gate
~~~

既存ファイルは上書きしません。--out なしは JSON 標準出力、--out は新規 JSON。通常の監査完了は 0。--gate を付けると、改訂後のいずれかの観測面で衝突する入力対や、複数の論理パラメータに由来する同名キーが一つでもあれば 1。入力・ファイルの誤りは 2。ゲートは意図的に反復される配列や空値の無視でも保留する厳しめの設定です。出力ファイルは直接新規作成するため、書き込みエラー時に部分ファイルが残ることがあります。

## 2. 合成契約を用意する

~~~json
{
  "version": 1,
  "parameters": [
    {
      "id": "stock",
      "kind": "scalar",
      "before": {"name":"stock","style":"form","explode":true},
      "after": {"name":"stock","style":"form","explode":true},
      "choices": [
        {"id":"off","value":null},
        {"id":"blue","value":"blue"}
      ]
    },
    {
      "id":"filters",
      "kind":"object",
      "before":{"name":"filters","style":"deepObject","explode":true},
      "after":{"name":"filters","style":"form","explode":true},
      "choices":[
        {"id":"off","value":null},
        {"id":"blue","value":{"stock":"blue"}}
      ]
    }
  ]
}
~~~

- 同じ id が改訂前後の同じ論理項目です。kind は scalar、array、object（平坦な文字列配列・オブジェクト）。
- 各 choices の id で値を同定します。null は省略であり、空文字とは区別。実際の JSON null を値として送信する表現ではありません。空配列・空オブジェクトは対象外。
- form は explode true/false、deepObject は object かつ true のみ。allowReserved:false 相当、RFC6570 の成分符号化を使用。
- ASCII の英字始まりの名前には英数字、_、-、. を使用可能、最大40文字。安定IDは . なし。同一版のパラメータ名、同一項目の選択肢ID・意味値の重複は拒否。オブジェクトキー昇順、パラメータ配列順で直列化。
- 1〜8項目、各1〜12選択肢、合計直積256件まで。配列/オブジェクト1〜12要素、値は制御文字・不正サロゲートのない100コードポイント以下。JSON は UTF-8、256 KiB以下、重複キー・未定義指定を拒否。
- 実際の OpenAPI ファイルから自動生成する機能はありません。独立に組み合わせ可能な合成値を手作業で列挙します。相関制約のある領域を直積で表せない場合は分割してください。

## 3. 何が読めるか

summary は全入力数、共有キーがある組合せ数、同値共有、新規共有、各観測面の変更数を示します。scenarios のケース番号→choices は組合せの証拠。before / after の fragments に出力順、owner、member（配列位置またはオブジェクトメンバー）、復号されたキー・値と符号化済みペアを記載します。非展開集合では member は null。cross_owner は同じキーを別の論理項目が供給した場合の出現位置、供給元、全値同一かを示します。

collisions の各観測面には、異なる入力ケースが等しい観測になったグループ、旧・新の衝突対の件数、新規／解消対の件数、先頭20対の証拠番号を記録します。件数はグループ数ではなく入力対の数です。ひとつのケース対が複数観測面で衝突するので合計しないでください。

- wire: 符号化済みクエリ成分そのもの（固定順）
- ordered_pairs: UTF-8 form 復号した順序付きキー・値ペア
- multimap: キー間順序を無視し、各キー内の値順序を保つ
- first / last: キーごとに最初／最後の値のみを残す
- last_drop_blank: 空文字のペアを除いて最後の値を残す（Python の parse_qsl 既定値に対応）

delimiters 例では tag=a%2Cb と tag=a,b は wire で区別できますが、先にまとめて値を復号すると同じ "a,b" です。適切な専用デコーダーなら生の区切りカンマで分割してから各要素を復号できます。この監査の各復号面は汎用フォーム解析後の情報の区別可能性であり、仕様準拠の全デシリアライザの挙動ではありません。

## 4. 限界と取り扱い

入力領域の全組合せに限る証明で、未列挙値、順序が異なる送信元、実 API サーバー・生成 SDK の解釈は保証しません。実サーバーを一切呼びません。deepObject が業務 API で利用可能か、実際の消費側が複数値をどう読むかは別途確認してください。アプリ内部で重複名の使用が意図的な場合もあります。セキュリティ検査ではなく、検索用の合成契約変更レビューです。

入力には URL 全体、認証情報、秘密、実個人データを入れないでください。レポートに値や仕様が入るため、共有には注意が必要です。ネットワーク、認証、Cookie、ヘッダー、パス、リクエスト本文、OpenAPI $ref、スキーマ検証、数値変換、ネスト、空コンテナ、OpenAPI 自動変換、任意 URI Template の展開、受け手の意味解析は対象外です。MIT ライセンス。

## 5. 検証を再現する

~~~sh
python3 tests/oracle.py
python3 tests/guards.py
~~~

オラクルに限り既存 Node.js（実測 v24.24.0）の標準 URLSearchParams を使います。ソフト本体は Node 不要です。合成例再生成は examples を別名に退避した新規作業コピーで python3 tests/fixtures.py。各実行結果は verification/ に同梱しています。
