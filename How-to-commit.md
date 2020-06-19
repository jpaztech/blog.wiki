## ブランチの説明

- `master`: 
- `preview`:

## 記事の作成手順

ここで作成する記事の markdown ファイルは `create-test-article.md` とします。

1. `jpaztech/blog` を自分のレポジトリに fork する
2. fork したレポジトリ `juyamagu/blog` を clone する: `git clone git@github.com/juyamagu/blog`
3. 記事用のブランチを切る: `git checkout -b article/create-test-article`
4. 適当なブラウザで編集する
5. ステージングする: `git add *`
6. コミットする: `git commit -m "add article/create-test-article"`
7. プッシュする: `git push origin article/create-test-article`
8. `jpaztech/blog` の `preview` にこれをマージ (プルリク) を投げる
9. [preview ページ](https://jpaztechblogstorage.z11.web.core.windows.net/preview/) を見て動作チェックする。問題が見つかれば手順 4 からやり直して修正する。
10. preview ページで問題がなければ `jpaztech/blog` の `master` ブランチにプルリクを投げる。サイト管理者によるマージを待つ。