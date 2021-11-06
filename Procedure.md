# 静的解析ツール（ESLint, Prettier）の導入

## インストールするパッケージ
- prettier（コード整形ツール）
- eslint（lintツール）
- eslint-config-prettier（ES Lintのコード整形ルールを全て無効にする）
- eslint-plugin-react（React用のES Lint）
- husky（gitのcommit時等に処理をhookできるようにする）
- lint-statged（commit時の処理の際にgitにstagingされたものだけをlintする）

```bash
npm install prettier@2.3.0 eslint@7.26.0 eslint-config-prettier@8.3.0 eslint-plugin-react@7.26.1 husky@6.0.0 lint-staged@11.0.0 --save-dev
```

## インストールするVSCodeパッケージ
- dbaeumer.vscode-eslint

## 手順

## 事前準備
```bash
npm install
export PATH=$PATH:./node_modules/.bin
```

## Linter, Prettierの実行

- コードを書いている最中に確認したい場合
    ```bash
    npm run fix
   ```

- コミット時の確認
    huskyの機能で自動で実行されます。ここでエラーが出ると、commitできません。

    `export PATH=$PATH:./node_modules/.bin`は、prettierコマンドを実行できるようにするために、PATHを通しています。

## トラブルシューティング

- husky使うには、nodeのバージョンが10以上である必要があります。

- コミット時に、huskyがうまく起動しない場合は、`prettier`のコマンドのパスが通っているか確認してください。

    ```bash
    prettier --version
    ```

## 参考
- https://qiita.com/soarflat/items/06377f3b96964964a65d
- https://qiita.com/awakia/items/3a05edfa135762d7952c