https://qiita.com/mitarashii/items/3023ef70f504b5956657

```bash
# オリジナルのリポジトリから最新の変更を取得します。
git fetch upstream

# 現在のブランチ（通常は main または master）に切り替えます。
git checkout main

# オリジナルのリポジトリの変更を自分のリポジトリにマージします。
git merge upstream/main

# マージした変更をフォークしたリポジトリにプッシュします。
git push origin main
```
