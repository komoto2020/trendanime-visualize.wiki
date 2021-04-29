# git
## Windows Powershellへのインストール  
https://qiita.com/kerobot/items/78372640127771f92ee0

## 初期設定
1. `git config --global user.name "<ユーザ名>"`  
1. `git config --global user.email "<Eメール>"`
1. リモートリポジトリとの紐づけ
    1. `git remote add origin "<URL>"`
    1. `git clone "<URL>"`

## Push
1. `git add -u, -A, <ファイルパス>`
1. `git commit -m "<メッセージ>"`
1. `git push origin <ブランチ>`

# venv
## 仮想環境作成
- `python -m venv <仮想環境名>`

## 仮想環境起動/終了  
- `trendanime-visualize/Scripts/activate`  
- `deactivate`
