## areEual関数を作成
以下のいずれかの場合は`true`
* `Var`で、`varType`が同じで、`varname`も同じ
* `iriref`が同じ
* `PrefixedName`で、`pn_prefix`と`pn_local`が同じ

## Compact mode
Rule [55] を修正
* `.`の前後で`s`が同じだったらマージする
  * `p`も同じだったらマージする
    * `o`が同じでなければ追加する

Rule [83] を修正
* `;`の前後の`p o`を比較
  * `p` が同じだったらマージする
  * `o` が同じだったらマージする

## Expanded mode
Rule [55] を修正
* `.`の前のトリプルについて、同じ`s`に対する`p o`を展開する

Rule [83] を修正
* `p`のあとに続く`objects`を展開