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

## ターミナルが起動する度にnodenvで設定したnodeが反映されるようにする(zsh)
```
export PATH="$HOME/.nodenv/bin:$PATH"
eval "$(nodenv init -)"
```

## インストール可能なnodeの一覧を表示
```
nodenv install --list 
```

## 指定バージョンのnodeをインストール
```
nodenv install 18.12.0
```

## インストールしたバージョンの確認
```
nodenv versions
```

## nodeをアンインストール
```

nodenv uninstall 18.12.0
```

## globalに設定
```
nodenv global 18.12.0
```

## globalの設定を確認
```
nodenv global
```

## localに設定
```
nodenv local 18.12.0
```

## localの設定を確認
```
nodenv local 18.12.0
```

## インストールリストにnodeの最新バージョンを追加する（Homebrew版）
```
brew upgrade node-build
```
