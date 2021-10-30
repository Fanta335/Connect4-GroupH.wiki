# ブランチ運用ルール

1. developブランチをclone

    ```bash
    git clone https://github.com/Fanta335/Connect4-GroupH.git -b develop
    ```

2. Issueを立てる

3. 自分でブランチを切ってコードを書く

    feature_branch_nameは、`feature/#12_replace_to_hamburger_menu`のように、issue_idとやることの組み合わせで作ると管理がしやすそう。命名規則は[こちら](https://qiita.com/c6tower/items/fe2aa4ecb78bef69928f)を参考にしました。

    ```bash
    git checkout -b feature_branch_name
    ```

4. 変更をコミット

    #issue_idを入れておくと、Github上でissueへのリンクが自動で作成されます。

    ```bash
    git commit -m '#issud_id + comment'
    ```

5. 変更をリモートリポジトリにプッシュ

    ```bash
    git push origin feature_branch_name
    ```

6. プルリクを使ってdevelopブランチにマージコミット

    プルリクのコメントに`close #issue_id`などを入れておくと、自動的にissueが閉じられる。
