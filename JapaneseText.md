# 技術者向け StoryMapJS

多くのユーザーは、StoryMapの作成に [StoryMapJS authoring tool](https://storymap.knightlab.com/) を使用するでしょう。しかし、StoryMapJSを最大限に制御したい場合は、この先を読み進めてください。

## StoryMapJSデータの管理

StoryMapJSは、ネイティブデータ形式としてJSONデータを使用します。Web上のファイルからデータを読み込むことも、任意の方法でJavaScriptオブジェクトを作成することもできます。URLからデータを読み込む場合、そのデータはStoryMapを表示しているページと同じサーバー上にあるか、適切にCORSヘッダーが設定されたサーバー上にある必要があります。（クロスドメインオリジン制限の詳細は、このドキュメントの範囲外です。）

StoryMapJSのJSON構文に関する完全な詳細は以下に記載されています。

## ページのセットアップ

次のようなコードを含める必要があります。

```html
<div id="mapdiv" style="width: 100%; height: 600px;"></div>

<link rel="stylesheet" href="https://cdn.knightlab.com/libs/storymapjs/latest/css/storymap.css">
<script type="text/javascript" src="https://cdn.knightlab.com/libs/storymapjs/latest/js/storymap-min.js"></script>

<script>
// storymap_data はURLまたはJavascriptオブジェクトのどちらでも可能です
var storymap_data = '/static/demo/demo.json';

// 特定の設定は、別のoptionsオブジェクト内で渡す必要があります
var storymap_options = {};

var storymap = new KLStoryMap.StoryMap('mapdiv', storymap_data, storymap_options);
window.onresize = function(event) {
    storymap.updateDisplay(); // これは自動的には行われません
}
</script>

```

StoryMapオブジェクトを作成する際、デフォルト設定を上書きしたい場合は、別の `options` パラメータ内で設定を渡すことができます。ただし、StoryMap 0.4.6以降では、これらを `storymap_data` JSON内で「トップレベル」キーとして直接指定することも可能になりました。

* `map_type`
* `map_subdomains`
* `map_as_image`
* `map_background_color`
* `language`
* `zoomify`
* `calculate_zoom`
* `call_to_action`
* `call_to_action_text`

また、指定されたフォントは埋め込みページ側でロードする必要があります。詳細は [StoryMap embed tool source code](https://github.com/NUKnightLab/StoryMapJS) を参照してください。

## JSON構文

StoryMapJSはまだベータ版であるため、JSON形式は変更される可能性があります。ほとんどの変更は追加であり、下位互換性が提供されるはずです。

**地図ベースのStoryMap**は、地理的な場所を使って物語を語ります。これらのStoryMapのJSONは以下の構造を持っています：

```json
{
    width: integer,                // 埋め込みツールに必須; StoryMapの幅
    height: integer,               // 埋め込みツールに必須; StoryMapの高さ
    font_css: string,              // オプション; フォントセット
    calculate_zoom: true,          // オプション; デフォルトは true
    storymap: {
        language: string,          // 必須; 2文字のISO言語コード
        map_type: string,          // 必須
        map_as_image: false,       // 必須
        map_subdomains: string,    // オプション
        slides: [object]           // 必須; スライドオブジェクトの配列（後述）
    }
}

```

`map_type` は、[Leafletのドキュメント](https://leafletjs.com/)に記載されているカスタムURLタイルテンプレートか、以下のコード値のいずれかになります：

* `stamen:toner-lite` - デフォルト
* `stamen:toner` - 高コントラストの白黒
* `stamen:toner-lines` - Tonerスタイルの線（主に道路）のみ
* `stamen:toner-labels` - Tonerスタイルのラベル（地名と道路）のみ
* `stamen:watercolor` - 芸術的な表現
* `osm:standard` - OpenStreetMapで使用される地図
* `mapbox:map-id` - `map-id` を [Mapbox Map ID](https://www.mapbox.com/) に置き換えてください（MapBoxアカウントが必要です）

`map_subdomains` は、カスタムURLタイルテンプレートを指定する場合にのみ関連します。必要な場合は、有効なサブドメイン置換文字（例："abc"）を並べた単一の文字列として指定します。

`calculate_zoom` はオプションです。StoryMapJSは、前のマップポイントと次のマップポイントの両方が見えるように、各スライドの最適なズームレベルを計算します。各スライドのズームレベルを自分で制御したい場合は、`calculate_zoom` オプションを `false` に設定し、各スライドに必ず `zoom` プロパティを設定してください。

**ギガピクセルStoryMap**は、大きな高解像度画像を使用して物語を語ります。これらのStoryMapのJSONは以下の構造を持っています：

```json
{
    width: integer,                    // 埋め込みツールに必須; StoryMapの幅
    height: integer,                   // 埋め込みツールに必須; StoryMapの高さ
    font_css: string,                  // オプション; UIコントロール/メッセージ用フォントセット
    calculate_zoom: true,              // オプション; map_as_image が true でない限りデフォルトは true
    storymap: {
        language: string,              // 必須; 2文字のISO言語コード
        map_type: "zoomify",           // 必須
        map_as_image: boolean,         // 必須; スライド位置間の接続線を省略する
        map_background_color:  string, // オプション; マップ背景の16進数カラー値
        zoomify: {
            path: string,              // 必須; ズーム可能画像フォルダへのURLパス
            width: integer,            // 必須; 画像の最大幅
            height: integer,           // 必須; 画像の最大高さ
            tolerance: decimal         // 必須; 表示許容誤差
        }
        slides: [object]               // 必須; スライドオブジェクトの配列（後述）
    }
}

```

`map_as_image` は、ギガピクセル画像が地図（歴史的な地図など）なのか、非地理的な画像なのかというヒントをStoryMapに与えます。`map_as_image` が `true` に設定されている場合、StoryMapは非地理的な画像を使用していると理解します。その場合、マーカーを結ぶ線は非表示になり、暗黙的に `calculate_zoom` オプションが `false` に設定されます。つまり、各スライドの `zoom` プロパティを確実に設定する必要があります。

**どちらのタイプのStoryMapにおいても：**

`language` 設定は、ユーザーインターフェースのコントロールとメッセージの言語を指定します。サポートされているコードは [こちら](https://www.google.com/search?q=https://github.com/NUKnightLab/StoryMapJS/tree/master/src/js/locale) で確認できます。

`font_css` 値は、フォントCSSファイルへのURL、または "stock:code"（例："stock:amatic-andika"）として指定する必要があります。カスタムフォントCSSファイルの定義方法の例については、[GitHubリポジトリ](https://github.com/NUKnightLab/StoryMapJS) を参照してください。上記の `code` の有効な値は、リポジトリ内のファイル名の `font.` と `.css` の間の部分です。利用可能なフォントの例は [この画像](https://github.com/NUKnightLab/StoryMapJS) で確認できます。

`slides` 配列内の各オブジェクトは以下の仕様を持っています：

```json
{
    type: "overview",      // オプション; 存在する場合は "overview" に設定する必要があります
    location: {            // "overview" スライド以外のすべてのスライドで必須
        lat: decimal,      // 地図上のポイントの緯度
        lon: decimal       // 地図上のポイントの経度
    },
    text: {                // media が存在する場合はオプション
        headline: string,
        text: string       // HTMLマークアップを含めることが可能
    },
    media: {               // text が存在する場合はオプション
        url: string,       // おすすめメディアのURL
        caption: string,   // オプション; メディアコンテンツの簡単な説明
        credit: string     // オプション; メディアコンテンツの作成者
    }
}

```

最初のスライドは「overview（概要）」スライドにすることを推奨します。概要スライドの地図には、後続のすべてのスライドの位置が表示されます。

メディアURLには、YouTube、Flickr、Vimeo、Twitterなど、さまざまなサービスを使用できます。サポートされているメディアタイプの概要は、[StoryMapJSのソースコード](https://github.com/NUKnightLab/StoryMapJS) で確認できます。
