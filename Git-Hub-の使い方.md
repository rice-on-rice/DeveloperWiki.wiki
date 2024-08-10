# 使い方

## ブランチの作成
### コマンド

## ブランチの作成
ブランチの作成
```command
git branch <ブランチ名>
```
ブランチの切り替え
```command
git checkout <ブランチ名>
```
ブランチの作成＆切り替え
```command
git checkout -b <ブランチ名>
```
使用例
```command
DeveloperWiki % git branch
* main
  sample-branch
DeveloperWiki % git checkout -b new-branch
Switched to a new branch 'new-branch'
DeveloperWiki % git branch
  main
* new-branch
  sample-branch
```


## PRの作成

## コマンド
git config --global user.name "XXXX"
git config --global user.email "XXXX@hogehoge.com"

$ git clone https://github.com/XXXX/XXXXXX.git


$ git add <ファイル名>

$ git commit -m "コミットメッセージ"

$ git status

$ git push origin <ブランチ名>

