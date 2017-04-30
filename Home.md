右のメニューから項目を選択してください

## 利用方法

当該リポジトリにすべてのデザインリソースは含まれます。

https://github.com/ruffnote/timecrowd-design をクローンしてご利用ください。

```
git clone https://github.com/ruffnote/timecrowd-design
```

## Bootstrap テーマ

### 利用

以下のCSSファイルを読み込んでご利用ください。

```
./packages/timecrowd-bootstrap/dist/bootstrap.min.css
```
```
# webpack
import 'timecrowd-bootstrap/dist/css/bootstrap.css'

# linkタグ
<link rel="alternate stylesheet" href="path/to/css/bootstrap.css">
```

### 開発と編集

以下を編集してください。

```
./packages/timecrowd-bootstrap
```

## アイコンフォント

### 利用

以下のCSSファイルを読み込んでご利用ください。

```
./packages/timecrowd-bootstrap/dist/iconfonts.css
```
```
# webpack
import 'timecrowd-iconfont/dist/iconfonts.css'

# linkタグ
<link rel="alternate stylesheet" href="path/to/css/iconfonts.css">
```

アイコンフォントは`.tc-`というプレフィックスを持ちます。
単独で利用する際は`i`タグで利用してください。

```
<i class="tc-alert" />
```

CSS等から利用する場合はunicode記号で以下のスニペットをご利用ください。

```
.example:before {
  content: "\61",
  font-family: "timecrowd",
  display: block,
  ...
}
```

記号一覧は以下から取得してください。
[https://github.com/ruffnote/timecrowd-design/blob/master/packages/timecrowd-iconfont/dist/iconfonts.css](https://github.com/ruffnote/timecrowd-design/blob/master/packages/timecrowd-iconfont/dist/iconfonts.css)

インラインSVGとして読み込む場合は、以下のスニペットをご利用ください。

```
# CSS
.example {
  background-image: url("data:image/svg+xml;base64,BASE64エンコードしたSVG");
}

# SCSS Variable
$custom-icon: str-replace(url("data:image/svg+xml;charset=utf8,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='SVGコード'/%3E%3C/svg%3E"), "#", "%23");
```

SVG一覧は以下から取得してください。
[https://github.com/ruffnote/timecrowd-design/blob/master/packages/timecrowd-iconfont/dist/fonts/timecrowd.svg](https://github.com/ruffnote/timecrowd-design/blob/master/packages/timecrowd-iconfont/dist/fonts/timecrowd.svg)

### 開発と編集

2017-05-01時点、公開された手順はありません。

## Reactコンポーネントとストーリー(モック)

2017-05-01時点、公開された手順はありません。

## 画像ファイル

### 利用

以下に含まれます。

```
./packages/timecrowd-assets
```

### 編集

- 作成したアセットは上記フォルダに入れてください
- gitでバージョン管理してください
