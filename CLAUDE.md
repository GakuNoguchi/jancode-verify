# JAN コード商品照合システム

店舗棚の商品写真とECサイトの商品画像を比較し、同一商品かを判定するシステム。

## スキル（.claude/skills/）

### `/compare <店舗写真> <EC画像>`
2枚の画像を比較し、同一商品かを判定する。
```
/compare test-images/store/product-a.jpg test-images/ec/product-a-amazon.jpg
```

### `/search <JANコード>`
JANコードからWebSearchで商品情報・EC画像URLを取得する。
```
/search 4904670464543
```

### `/verify <店舗写真>`
一気通貫で実行: バーコード読取 → EC検索 → 画像比較判定。
```
/verify test-images/store/IMG_9744.jpg
```

## テスト画像の配置

- `test-images/store/` — 店舗で撮影した商品写真
- `test-images/ec/` — ECサイトから保存した商品画像

## 注意: HEIC画像

iPhoneのHEIC画像はサイズが大きく読み込めない場合がある。事前にJPGに変換すること:
```
sips -s format jpeg -s formatOptions 60 input.HEIC --out output.jpg && sips -Z 800 output.jpg
```
