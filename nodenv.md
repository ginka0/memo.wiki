## nodenvとは
Node.jsのバージョンを管理するためのバージョン管理ツール

## homebrewでインストール
```
brew install nodenv
```

## nodenvのバージョンを表示
```
nodenv -v
```

## インストール可能なnodeの一覧を表示
```
nodenv install --list 
```

## 指定バージョンのNodeをインストール
```
nodenv install 18.12.0
```
[^1]: 18.12.0を指定した例

### インストールしたバージョンの確認
```
nodenv versions
```
