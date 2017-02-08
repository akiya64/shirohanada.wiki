[カテゴリーにExtraFieldsを付与する en](https://en.bainternet.info/wordpress-category-extra-fields/)  
[「続きを読む」のカスタマイズ](https://wpdocs.osdn.jp/%E3%80%8C%E7%B6%9A%E3%81%8D%E3%82%92%E8%AA%AD%E3%82%80%E3%80%8D%E3%81%AE%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%9E%E3%82%A4%E3%82%BA)  
[WordPressのカテゴリーにカスタムフィールドを追加する](http://www.webopixel.net/wordpress/436.html)  

get_option / update_optionにてカスタムフィールドの保存と取得はできた。

ただし、カテゴリーごとのフラグをセットできていない。
ダッシュボードでのカテゴリーIDを取得できていないため。

[クエリ概要](https://wpdocs.osdn.jp/%E3%82%AF%E3%82%A8%E3%83%AA%E6%A6%82%E8%A6%81)  
get_query_var()にてCategory_IDをダッシュボードでも取得する必要がある。