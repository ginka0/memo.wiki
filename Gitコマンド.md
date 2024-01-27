## Gitの設定をする。
ホームディレクトリの.gitconfigファイルに設定する。
```
git config --global 設定項目名 設定値
```
設定を削除する。
```
git config --global --unset 設定項目名
```
設定値の一覧を確認する。
```
git config --list
```
特定の設定値を確認する。
```
git config 設定項目名
```
ユーザー名を設定する。
```
git config --global user.name ユーザー名
```
メールアドレスを設定する。
```
git config --global user.email メールアドレス
```
Visual Studio Codeを設定する。
```
git config --global core.editor "code --wait"
```
標準ブランチ名を設定する。
```
git config --global init.defaultBranch デフォルトブランチ名
```

## ローカルリポジトリを作成する。
```
git init
```

## ステージングエリアに変更を登録する。
カレントディレクトリ配下のすべてのファイルを追加。
```
git add .
```
「AA」ディレクトリ配下のファイルをすべて追加。
```
git add AA
```
「AA」ディレクトリ配下のX.mdを追加
```
git add AA/X.md
```

## 変更を取り消す
ステージから指定されたファイルの情報を取得し、ワークツリーに反映する。
```
git checkout -- ファイル名
```

ステージから指定されたディレクトリの情報を取得し、ワークツリーに反映する。
```
git checkout -- ディレクトリ名
```

任意のファイルすべての情報を取得し、ワークツリーに反映する。
```
git checkout -- .
```

## コミットを作成する。
エディターを開いてコミットメッセージを記入してコミットする。
```
git commit
```
コミットメッセージを１行記入してコミットする。
```
git commit -m "コミットメッセージ"
```

## Git管理下のファイルやディレクトリを削除する。
```
git rm 
```

## ワークツリーの変更を取り消す。
```
git checkout
```

## ステージングエリアに追加した変更をワークツリーへ戻す。
```
git reset
```

## ローカルリポジトリの状態を確認する。
```
git satus
```

## 各エリアの差分を確認する。
ワークツリーとステージングエリアの差分を確認する。
```
git diff
```
ステージングエリアとGitディレクトリの差分を確認する。
```
git diff --cached
```

## コミットの履歴を確認する。
```
git log
```