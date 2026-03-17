# JAN コード商品照合システム

店舗棚の商品写真と EC サイトの商品画像を比較し、同一商品かを判定する [Claude Code](https://docs.anthropic.com/en/docs/claude-code) スキルセット。

## 概要

店舗で撮影した商品写真から、バーコード（JANコード）を読み取り、EC サイトの正規商品情報と照合して「同じ商品か？」を判定します。

Claude Vision による画像認識と WebSearch を組み合わせ、外部 API キーなしで動作します。

## 必要なもの

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code)（インストール済みであること）

## セットアップ

```bash
git clone https://github.com/GakuNoguchi/jancode-verify.git
cd jancode-verify
```

テスト用画像を配置します:

```bash
mkdir -p test-images/store test-images/ec
# test-images/store/ に店舗で撮った商品写真を置く
# test-images/ec/ に EC サイトから保存した商品画像を置く
```

## 使い方

Claude Code を起動して、スラッシュコマンドで実行します。

### `/verify <店舗写真>` — 一気通貫照合（メインコマンド）

店舗写真1枚から、バーコード読取 → EC検索 → 照合判定まで自動実行します。

```
/verify test-images/store/product-back.jpg
```

バーコードが写った裏面の写真を渡すと最も精度が高くなります。

### `/compare <店舗写真> <EC画像>` — 画像比較

2枚の画像を直接比較して同一商品かを判定します。

```
/compare test-images/store/product.jpg test-images/ec/product-amazon.jpg
```

### `/search <JANコード>` — 商品検索

JAN コードから商品情報を WebSearch で検索します。

```
/search 4904670464543
```

## 出力例

```
## 照合結果

### Step 1: バーコード読み取り
- JANコード: 4904670464543
- 写真から読み取れた情報: 焼酎ハイボール、宝マーク

### Step 2: EC商品検索
- 商品名: タカラ 焼酎ハイボール レモン
- メーカー: 宝酒造株式会社
- スペック: 350ml / ALC.7%

### Step 3: 照合判定
判定: 一致
確信度: high
```

## 判定の観点

| 観点 | 内容 |
|------|------|
| パッケージデザイン | 色、レイアウト、ロゴの位置と形状 |
| 商品名・ブランド名 | テキストの一致（日本語・英語） |
| 商品の形状 | 容器の形、サイズ感 |
| バリエーション | 味・容量・限定版の区別 |

## 注意事項

- iPhone の HEIC 画像はサイズが大きく読み込めない場合があります。事前に JPG に変換してください:
  ```bash
  sips -s format jpeg -s formatOptions 60 input.HEIC --out output.jpg && sips -Z 800 output.jpg
  ```
- `test-images/` は `.gitignore` で除外されています。テスト画像は各自で用意してください。

## ファイル構成

```
.
├── .claude/
│   └── skills/
│       ├── compare/
│       │   └── SKILL.md    # 画像比較スキル
│       ├── search/
│       │   └── SKILL.md    # JANコード検索スキル
│       └── verify/
│           └── SKILL.md    # 一気通貫照合スキル
├── test-images/             # テスト画像（.gitignore）
│   ├── store/               # 店舗撮影写真
│   └── ec/                  # EC商品画像
├── CLAUDE.md
└── README.md
```

## ライセンス

MIT
