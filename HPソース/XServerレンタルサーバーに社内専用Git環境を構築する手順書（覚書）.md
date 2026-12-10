# XServerレンタルサーバーに社内専用Git環境を構築する手順書

**対象環境：** XServerレンタルサーバー・スタンダードプラン\
**クライアント環境：** Windows／PowerShell／SourceTree\
**構築方式：** SSH＋Git（Bare Repository）

------------------------------------------------------------------------

## 1. 構築の目的

XServerレンタルサーバー上に、社内で使用するプログラムのソースコードを保管・管理するためのGit環境を構築します。

GitHubのようにソースコードの変更履歴を管理し、複数人で共同開発できる環境を目指します。今回はGitLabなどの大規模システムをインストールせず、XServer標準のSSH機能とGitを利用します。

### 1-1. 構築方法の比較

  方法                             内容
  -------------------------------- ------------------------------------
  ① XServer VPS＋GitLab            本格的な社内Git管理画面を構築
  ② XServerレンタルサーバー＋Git   SSHとGitを使ってソースコードを管理

今回は追加のVPS契約が不要な②を採用します。

### 1-2. 最終的な構成

``` text
XServer
│
├── private-git/
│   ├── training.git/
│   ├── wordpress.git/
│   └── company-tools.git/
│
├── xs010874.xsrv.jp/
│   └── public_html/
│       └── ホームページ
│
└── その他のファイル
```

-   `private-git`：Git専用の非公開保管場所
-   `training.git`：社内研修システム用
-   `wordpress.git`：WordPress用（今後作成予定）
-   `company-tools.git`：社内ツール用（今後作成予定）
-   `public_html`：一般公開するWebサイト

> **重要：** Git保管庫は必ず `public_html` の外に設置します。

### 1-3. 今回実現する機能

-   プログラムの変更履歴管理
-   ソースコードの保管
-   WindowsからのGit操作
-   SourceTreeによる視覚的なGit管理
-   SSH公開鍵認証による接続

> この構成はGitのリモート保管庫です。GitHubのようなブラウザ上の管理画面、プルリクエスト、Web上での直接編集機能は標準では備えていません。

------------------------------------------------------------------------

## 2. STEP 1：SSH公開鍵を登録する

### 目的

WindowsからXServerへ安全に接続するため、SSH公開鍵認証を設定します。

### 操作手順

1.  XServerのサーバーパネルにログインします。
2.  「SSH設定」を開きます。
3.  「＋公開鍵を登録」をクリックします。
4.  以下の内容を設定します。

  項目           設定内容
  -------------- --------------------
  ラベル         `tiera-main-pc`
  鍵の生成方法   自動生成
  パスフレーズ   安全な文字列を設定

5.  「登録して秘密鍵をダウンロードする」をクリックします。

### 秘密鍵の保存

ダウンロードした秘密鍵をWindowsに保存します。

保存先の例：

``` text
C:\Users\ユーザー名\.ssh\
```

今回使用した秘密鍵：

``` text
xs010874.key
```

実際の作業ではDownloadsフォルダに保存しました。

**注意事項**

-   秘密鍵は他人に渡さないでください。
-   メールやチャットで送信しないでください。
-   Gitリポジトリに登録しないでください。
-   パスフレーズを設定してください。
-   安全な場所に保管してください。

------------------------------------------------------------------------

## 3. STEP 2：SSH接続を有効にする

XServerのサーバーパネルでSSH設定を確認します。

  項目         設定
  ------------ ---------------
  SSH設定      ON
  公開鍵       登録済み
  接続ポート   10022
  認証方式     SSH公開鍵認証

これでXServer側のSSH接続準備が完了します。

------------------------------------------------------------------------

## 4. STEP 3：WindowsのSSH機能を確認する

### 目的

Windows側でSSH接続が利用できるか確認します。

### 操作手順

1.  WindowsでPowerShellを開きます。
2.  以下のコマンドを入力します。

``` powershell
ssh -V
```

### 正常な表示例

``` text
OpenSSH_for_Windows_9.x
```

バージョン番号は異なっていても問題ありません。

  表示結果                     判定
  ---------------------------- ---------------------
  `OpenSSH_for_Windows...`     OK
  `ssh は認識されていません`   SSH機能の追加が必要

> ここで確認しているのはWindows側のSSH機能です。まだXServerには接続していません。

------------------------------------------------------------------------

## 5. STEP 4：XServerへのSSH接続

### 5-1. 接続情報を確認する

今回使用した接続情報は以下のとおりです。

  項目         設定内容
  ------------ --------------------
  ホスト名     `xs010874.xsrv.jp`
  ユーザー名   `xs010874`
  ポート番号   `10022`
  認証方式     SSH公開鍵認証
  秘密鍵       `xs010874.key`

### 5-2. 秘密鍵の保存場所を確認する

PowerShellで以下を実行します。

``` powershell
Get-ChildItem "$env:USERPROFILE\Downloads\*.key"
```

秘密鍵ファイルが表示されればOKです。

### 5-3. SSH接続する

以下のコマンドを実行します。

``` powershell
ssh -i "$env:USERPROFILE\Downloads\xs010874.key" -p 10022 xs010874@xs010874.xsrv.jp
```

秘密鍵のファイル名や保存場所が異なる場合は変更してください。

### 5-4. 初回接続時の確認

初回接続時に以下の表示が出る場合があります。

``` text
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

接続先が正しいことを確認し、XServerのサーバーパネルに表示されているホスト鍵フィンガープリントと照合します。

一致していることを確認してから `yes` と入力します。

その後、秘密鍵のパスフレーズを入力します。

> 入力中に文字や「\*」が表示されないのは正常です。

### 5-5. SSH接続成功の確認

以下のような表示になれば接続成功です。

``` text
[xs010874@sv16086 ~]$
```

------------------------------------------------------------------------

## 6. STEP 5：秘密鍵のアクセス権限エラーを解決する

### 発生したエラー

``` text
WARNING: UNPROTECTED PRIVATE KEY FILE!

Permissions for '...xs010874.key'
are too open.

This private key will be ignored.
```

### 原因

秘密鍵ファイルのアクセス権限が広すぎるため、WindowsのSSHが安全上の理由で秘密鍵を読み込まなかったことが原因です。

### 解決方法

PowerShellで以下を順番に実行します。

**① 秘密鍵の保存先を指定**

``` powershell
$key = "$env:USERPROFILE\Downloads\xs010874.key"
```

**② 継承されているアクセス権限を解除**

``` powershell
icacls $key /inheritance:r
```

**③ 現在のWindowsユーザーだけに読み取り権限を付与**

``` powershell
icacls $key /grant:r "$($env:USERNAME):(R)"
```

**④ 設定結果を確認**

``` powershell
icacls $key
```

これで秘密鍵へのアクセス権限を制限します。

### もう一度SSH接続する

``` powershell
ssh -i "$env:USERPROFILE\Downloads\xs010874.key" -p 10022 xs010874@xs010874.xsrv.jp
```

パスフレーズを入力します。

以下の表示になれば成功です。

``` text
[xs010874@sv16086 ~]$
```

------------------------------------------------------------------------

## 7. STEP 6：XServer側のGitを確認する

SSH接続中の画面で以下を実行します。

``` bash
git --version
```

### 確認結果

``` text
git version 2.43.7
```

**確認結果：成功**

XServer側にGitがインストールされていることを確認しました。

> 通常のレンタルサーバーでは、VPSのように自由にソフトウェアをインストールできるとは限りません。今回の環境では既存のGitを利用します。

### SSH接続を終了する

``` bash
exit
```

------------------------------------------------------------------------

## 8. STEP 7：Git専用フォルダを作成する

### 目的

一般公開するWebサイトとは別に、Git専用の非公開フォルダを作成します。

### 8-1. 現在の場所を確認する

SSH接続後、以下を実行します。

``` bash
pwd
```

続けて、

``` bash
ls -la
```

現在のディレクトリとファイルを確認します。

### 8-2. Git保管庫用フォルダを作成する

``` bash
mkdir -p ~/private-git
```

ホームディレクトリ直下に `private-git` を作成します。

### 8-3. 保存場所を確認する

``` bash
realpath ~/private-git
```

確認結果：

``` text
/home/xs010874/private-git
```

この場所であれば `public_html` の外側です。

### 8-4. アクセス権限を設定する

``` bash
chmod 700 ~/private-git
```

所有ユーザー以外からのアクセスを制限します。

### 8-5. 設定結果を確認する

``` bash
ls -ld ~/private-git
```

理想的な表示：

``` text
drwx------ ... private-git
```

### 確認結果

-   Git専用フォルダ作成：成功
-   Web公開領域との分離：確認済み
-   アクセス権限の設定：実行済み

Git保管場所：

``` text
/home/xs010874/private-git
```

------------------------------------------------------------------------

## 9. STEP 8：社内研修システム用Git保管庫を作る

### 目的

社内研修システムのプログラムを管理するためのGitリポジトリを作成します。

リポジトリ名：

``` text
training.git
```

### 8-1. Git専用フォルダの権限を確認する

``` bash
ls -ld ~/private-git
```

### 8-2. Gitリポジトリを作成する

``` bash
git init --bare ~/private-git/training.git
```

通常の作業用フォルダではなく、Gitの履歴を保管するための専用リポジトリを作成します。

### 8-3. アクセス権限を制限する

``` bash
chmod -R go-rwx ~/private-git/training.git
```

所有ユーザー以外からのアクセスを制限します。

### 8-4. 作成できたか確認する

``` bash
git --git-dir=$HOME/private-git/training.git rev-parse --is-bare-repository
```

正常な場合：

``` text
true
```

### 確認結果

-   Gitリポジトリ作成：成功
-   Bare Repository確認：成功
-   アクセス権限設定：実行済み

> 初期ブランチ名 `master` に関する警告はエラーではありません。

------------------------------------------------------------------------

## 10. STEP 9：Windows側からGit接続を確認する

### 目的

WindowsのPowerShellからXServerのGit保管庫に接続できるか確認します。

> **重要：**
> この作業はXServerのSSH接続を終了し、Windows側のPowerShellで実行します。

### 9-1. SSH接続を終了する

``` bash
exit
```

以下のようなWindows側の表示になっていることを確認します。

``` text
PS C:\Users\user>
```

### 9-2. Windows側のGitを確認する

``` powershell
git --version
```

確認結果：

``` text
git version 2.56.1.windows.2
```

**確認結果：成功**

### 9-3. Git接続テストを実行する

``` powershell
git ls-remote ssh://xs010874@xs010874.xsrv.jp:10022/home/xs010874/private-git/training.git
```

このコマンドはXServer上のGit保管庫に接続できるか確認するものです。

まだファイルのアップロードや変更は行いません。

### 9-4. 初回接続時のホスト鍵確認

以下のような表示が出る場合があります。

``` text
The authenticity of host
'[xs010874.xsrv.jp]:10022' can't be established.
```

XServerのサーバーパネルにある「SSH設定」→「SSHソフト設定」からホスト鍵フィンガープリントを確認します。

ED25519、ECDSA、RSAのうち、画面に表示された鍵の種類と一致するものを照合します。

今回の確認画面に表示されたECDSAの値：

``` text
SHA256:brAFeRLYMuNHrfGUH9ym44gXTndFfG+5ETnhoYVwkyU
```

> この値は今回確認した際の記録です。接続時には必ず管理画面に表示されている値と照合してください。

### 9-5. Gitが秘密鍵を読み込めるようにする

最初の接続テストでは、Windows側のGitが秘密鍵を指定していなかったため、SSH認証に失敗しました。

PowerShellで以下を実行します。

``` powershell
$env:GIT_SSH_COMMAND = 'ssh -i "C:\Users\user\Downloads\xs010874.key" -o IdentitiesOnly=yes'
```

この設定により、GitがSSH接続するときに指定した秘密鍵を使用します。

> この設定は現在のPowerShellセッション内で有効です。PowerShellを閉じると解除されます。

### 9-6. 再度接続テストを実行する

``` powershell
git ls-remote ssh://xs010874@xs010874.xsrv.jp:10022/home/xs010874/private-git/training.git
```

必要に応じて秘密鍵のパスフレーズを入力します。

### 正常な結果

空のGitリポジトリなので、何も表示されずにPowerShellの入力待ちに戻ります。

``` text
PS C:\Users\user>
```

### 確認結果

-   Windows側のGit：成功
-   秘密鍵の読み込み：成功
-   パスフレーズ認証：成功
-   XServerのGit保管庫への接続：成功

> `WARNING: connection is not using a post-quantum key exchange algorithm.`
> という警告は、今回の認証エラーの原因ではありません。

------------------------------------------------------------------------

## 11. STEP 10：SourceTreeと接続する

### 目的

普段のGit操作をPowerShellではなく、SourceTreeの画面から行えるようにします。

### 10-1. SourceTreeを起動する

WindowsでSourceTreeを開きます。

### 10-2. 新規クローンを選択する

SourceTree上部の「新規」から「URLからクローン」を選択します。

### 10-3. 接続情報を入力する

  項目           入力内容
  -------------- ----------------------------------------
  ソースURL      下記のURL
  保存先のパス   `C:\Users\user\Documents\Git\training`

ソースURL：

``` text
ssh://xs010874@xs010874.xsrv.jp:10022/home/xs010874/private-git/training.git
```

保存先：

``` text
C:\Users\user\Documents\Git\training
```

### 10-4. SSH秘密鍵を設定する

SourceTreeのバージョンによって画面表示が異なります。

基本方針は以下のとおりです。

  項目              設定
  ----------------- ----------------
  SSHクライアント   OpenSSH
  SSH秘密鍵         `xs010874.key`

SourceTreeのSSH設定画面で秘密鍵の保存場所を指定します。

例：

``` text
C:\Users\user\Downloads\xs010874.key
```

パスフレーズを求められた場合は入力します。

### 10-5. クローンを実行する

設定内容を確認してクローンを実行します。

成功するとSourceTreeに `training` というリポジトリが表示されます。

> 空のリポジトリをクローンした場合、作業フォルダにはまだプログラムが存在しません。

------------------------------------------------------------------------

## 12. 現在までの構築状況

  作業内容                         状態
  -------------------------------- ----------
  SSH公開鍵登録                    完了
  SSH接続有効化                    完了
  Windows SSH確認                  完了
  XServer SSH接続                  完了
  秘密鍵の権限修正                 完了
  XServer側Git確認                 完了
  Git専用フォルダ作成              完了
  public_htmlとの分離              完了
  training.git作成                 完了
  Bare Repository確認              完了
  Windows側Git確認                 完了
  WindowsからのSSH認証             完了
  Git接続テスト                    完了
  SourceTree接続設定               作業対象
  研修システムのソースコード登録   未実施

------------------------------------------------------------------------

## 13. 今後の作業

### STEP 11：研修システムのプログラムをGitに登録する

現在の `training.git` は空の状態です。

次はWindows側の作業フォルダに研修システムのプログラムを配置し、Gitに登録します。

予定している作業：

1.  研修システムのプログラムを作業フォルダに配置
2.  SourceTreeでGit管理を開始
3.  ファイルをステージング
4.  コミットを実行
5.  XServerへプッシュ
6.  XServer側に履歴が保存されたことを確認

### STEP 12：共同編集者の設定

複数人で利用する場合は、共同編集者ごとにSSH公開鍵を登録し、Git保管庫へのアクセス方法と権限を整備します。

現在の `private-git` および `training.git`
は所有ユーザー以外のアクセスを制限しているため、現状のままでは別ユーザーがそのまま利用できるわけではありません。

共同利用を開始する前に、サーバー側のユーザー管理・グループ権限・SSH認証方法を設計します。

秘密鍵の共有による運用は行いません。

### STEP 13：WordPress用Git保管庫を作成する

``` bash
git init --bare ~/private-git/wordpress.git
```

### STEP 14：社内ツール用Git保管庫を作成する

``` bash
git init --bare ~/private-git/company-tools.git
```

### STEP 15：バックアップ体制を整備する

Git保管庫はサーバー内だけでなく、別の安全な場所にも定期的にバックアップします。

また、データベースのパスワード、APIキー、秘密鍵などはGitに登録しません。

------------------------------------------------------------------------

## 14. セキュリティ上の注意事項

1.  Git保管庫は `public_html` の外に設置する。
2.  SSHは公開鍵認証を使用する。
3.  秘密鍵にはパスフレーズを設定する。
4.  秘密鍵のアクセス権限を制限する。
5.  Git保管庫のアクセス権限を必要最小限にする。
6.  データベースのパスワードやAPIキーをGitに登録しない。
7.  定期的にGit保管庫のバックアップを取る。
8.  共同編集者には個別のSSH鍵を使用させる。
9.  不要になった公開鍵は無効化する。
10. 本番公開用のファイルと開発用のファイルを区別する。

------------------------------------------------------------------------

## 15. 最終的な運用イメージ

``` text
【Windowsパソコン】
       │
       │ SourceTree
       │ SSH公開鍵認証
       ▼
【XServer】
       │
       ├── private-git/
       │     ├── training.git
       │     ├── wordpress.git
       │     └── company-tools.git
       │
       └── public_html/
             └── 公開Webサイト
```

Gitはプログラムの保管・履歴管理を担当します。

Webサイトは `public_html` から公開します。

研修システムは受講者がログインして利用します。

データベースには受講者情報や学習履歴を保管します。

このように役割を分離することで、安全性と管理のしやすさを高めます。

------------------------------------------------------------------------

**以上で、XServerレンタルサーバーを利用した社内専用Git環境の基本構築は完了です。**
