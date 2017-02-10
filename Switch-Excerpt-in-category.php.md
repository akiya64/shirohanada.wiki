# 抜粋表示切り替え機能
指定したカテゴリーテンプレートでは抜粋を表示するようにしたい。
子テーマに develop-category.phpを用意して、developカテゴリーのみ抜粋表示を実現した。
これを、Shirohanadaの機能として実装したい。

副次的に、初期構想の「画像のみ表示するカテゴリーテンプレート」に近いことが実現する。
画像が主のカテゴリー（Photo,Illust)で全文表示とすると、画像だけがずらずらっと並ぶ。
他で抜粋にすると記事がカードのようになる。

## 実装内容

ダッシュボードからカテゴリーごとに抜粋表示フラグを設定し、カスタムフィールドに保存。
カテゴリー表示の時は、カスタムフィールドのフラグを取得して、全文表示・抜粋表示を切り替える。

参考：  
[カテゴリーにExtraFieldsを付与する en](https://en.bainternet.info/wordpress-category-extra-fields/)  
[「続きを読む」のカスタマイズ](https://wpdocs.osdn.jp/%E3%80%8C%E7%B6%9A%E3%81%8D%E3%82%92%E8%AA%AD%E3%82%80%E3%80%8D%E3%81%AE%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%9E%E3%82%A4%E3%82%BA)  
[WordPressのカテゴリーにカスタムフィールドを追加する](http://www.webopixel.net/wordpress/436.html)  

## テストベッドで試行したこと

```get_option``` / ```update_option``` にてカスタムフィールドの保存と取得はできた。

ただし、カテゴリーごとのフラグをセットできていない。
ダッシュボードでのカテゴリーIDを取得できていないため。

```get_query_var()``` にてCategory_IDをダッシュボードでも取得する必要がある。[クエリ概要](https://wpdocs.osdn.jp/%E3%82%AF%E3%82%A8%E3%83%AA%E6%A6%82%E8%A6%81)

## カテゴリー編集画面でのカスタムフィールド取得

WP_QUERYはテンプレート表示用なので、ダッシュボードでは何も取得できない。

```add_action``` はフィルターに応じた引数を渡す仕様となっているので、```add_action```で呼び出したときの引数からカテゴリーIDは取り出せる。

[Plugin API/Action Reference/edit category form](https://codex.wordpress.org/Plugin_API/Action_Reference/edit_category_form) これがサンプルで紹介されていたが、4.7現在で非推奨。  
[taxonomy_edit_form_fields](https://developer.wordpress.org/reference/hooks/taxonomy_edit_form_fields/) 現行はこちら。taxonomyは'category'を指定する。

引数の```$tag```の内容

```
WP_Term Object (
    [term_id] => 253 
    [name] => Develop
    [slug] => develop
    [term_group] => 0
    [term_taxonomy_id] => 254
    [taxonomy] => category
    [description] => 
    [parent] => 0 
    [count] => 15 
    [filter] => edit
)
```

## カスタムフィールドへの格納

フックするアクションは [edited_$taxonomy](https://codex.wordpress.org/Plugin_API/Action_Reference/edited_$taxonomy)

辞書配列にして1レコードでまとめたい。
[http://qiita.com/kouichi_hoshi/items/20e9dbdda5107c8a8f3d](http://qiita.com/kouichi_hoshi/items/20e9dbdda5107c8a8f3d)

カスタムフィールドを使う必要はなかった。

wp_optionテーブルに twentytwelve_theme_modとかあるので、テーマごとにカスタマイズ用の値を保存しておくレコードがある模様。  
ありました、theme_modとして、WordPress2.0からある。

［テーマカスタムAPI］(http://wpdocs.osdn.jp/%E3%83%86%E3%83%BC%E3%83%9E%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%9E%E3%82%A4%E3%82%BA_API)
キーを指定すればget_theme_mod / set_theme_mod で簡単にget/setできました。

## Validation
CodeSnifferにてValidationのエラー。  
ルールセット「WordPressCodingStandard」開発者による解決策  
[Fixing errors for input data](https://github.com/WordPress-Coding-Standards/WordPress-Coding-Standards/wiki/Fixing-errors-for-input-data)

### Nonceの実装
フォームにWordPressからトークンを発行させて、トークンで認証を取ることで、不正投稿を防ぐNonceという仕組みがある。  
[WordPress Nonce](https://wpdocs.osdn.jp/WordPress_Nonce)  

カテゴリーの編集時に ```_nonce``` トークンが発行されるが、Verify時のキーが分からない。  
``` show_excerpt_nonce ``` を別途発行して認証することとした。