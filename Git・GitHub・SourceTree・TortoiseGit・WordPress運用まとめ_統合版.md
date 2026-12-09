# Git・GitHub・SourceTree・TortoiseGit・WordPress運用まとめ

## 1. 開発環境と各ツールの役割

| ツール | 役割 |
|---|---|
| Git | ソースコードの変更履歴を記録する仕組み |
| GitHub | ソースコードの保管・共有 |
| SourceTree | 変更履歴の確認、コミット、Push、PullなどのGit操作 |
| Visual Studio Code | プログラムの編集 |
| TortoiseGit | Windowsエクスプローラー上にGitの状態をアイコン表示 |
| XServer | Webサイトの公開、SSH接続、非公開Git保管庫 |

SourceTreeとTortoiseGitは併用できます。SourceTreeで履歴や同期を管理し、TortoiseGitでエクスプローラーからファイルの状態を確認します。

## 2. GitHubのリポジトリ構成案

プロジェクトごとにリポジトリを分けて管理します。

| システム | リポジトリ名の例 |
|---|---|
| 社内ホームページ | `company-homepage`（既存の記録では`HP`） |
| 社内研修システム | `training-system` |
| 勤怠管理システム | `attendance-system` |
| 顧客管理システム | `customer-system` |
| 新規システム | システムごとに作成 |

会社で複数人が利用する場合は、個人アカウントではなく会社用GitHub Organizationを用意する案があります。

## 3. GitHub・SourceTreeの導入と基本操作

1. Gitをインストールする。
2. GitHubアカウントを用意する。会社利用ではOrganizationの利用を検討する。
3. SourceTreeをインストールし、コミットに記録する名前とメールアドレスを設定する。
4. SourceTreeからGitHubへ接続する。OAuthを推奨し、必要に応じてPersonal Access Tokenを利用する。
5. リポジトリをHTTPSまたはSSHでクローンする。
6. 変更を確認してコミットし、GitHubへPushする。最新版はPullで取得する。

SourceTreeでは、変更ファイル、変更者、変更日時、過去の履歴を確認できます。過去のバージョンへの復元や複数人の変更の統合にも使えます。

GitHubの通常パスワードはGit認証には使えません。認証エラーが出る場合は、Windowsの資格情報マネージャーに古い`github.com`の資格情報が残っていないか確認します。SSH接続を使う場合は、SourceTreeのSSH設定と公開鍵の登録が必要です。

## 4. WordPressをGit管理する範囲

WordPressは、テーマやプラグインなどの**ファイル**と、記事・設定などを保存する**データベース**で構成されます。GitHubで管理できるのはファイルであり、記事やデータベースは含まれません。

通常は自作テーマ、子テーマ、自作プラグインをGit管理します。再入手できる親テーマや他社製プラグインは、通常は管理対象に含めません。

### Gitに含めないファイル・フォルダ

- `wp-config.php`（データベース認証情報を含む）
- `wp-content/uploads/`（アップロード画像など）
- `wp-content/cache/`
- `*.log`
- `.DS_Store`、`Thumbs.db`
- `node_modules/`（通常は除外。プロジェクトに応じて判断）
- パスワード、APIキーなどの秘密情報

テーマフォルダだけを管理する場合の`.gitignore`例：

```gitignore
.DS_Store
Thumbs.db
*.log
node_modules/
```

サイト全体を対象にする場合は、少なくとも次も除外します。

```gitignore
wp-config.php
wp-content/uploads/
wp-content/cache/
```

`.gitignore`はGitに登録しないファイルやフォルダを記すテキストファイルです。ファイル名が`.gitignore.txt`にならないよう注意します。

## 5. XServer上のWordPress子テーマをGitHubに登録する

作業記録によると、WordPressはXServer上の`public_html/tiera-homepage`にあり、使用中の子テーマは`lightning-child`です。親テーマ`lightning`やWordPress標準テーマは対象から外し、子テーマだけを登録する方針です。

### 子テーマを取得する

1. XServerのサーバーパネルから「ファイル管理」を開く。
2. `public_html` → `tiera-homepage` → `wp-content` → `themes`へ移動する。
3. `lightning-child`をダウンロードし、パソコンでZIPを解凍する。
4. 解凍したフォルダに`style.css`、`functions.php`、`assets`などがあることを確認する。

### GitHubに登録する

ブラウザーで既存ファイルをアップロードする方法のほか、GitHub DesktopやSourceTreeを使う方法があります。作業記録では、GitHubに`HP`というリポジトリを作成し、ブラウザーから子テーマのファイルをアップロードしたとされています。ブラウザーを使う場合は、`lightning-child`フォルダそのものではなく、中身（`style.css`、`functions.php`、`assets`など）をアップロードします。継続的に更新する場合はGitHub DesktopまたはSourceTreeで管理します。

作業記録ではリポジトリ`HP`はPublicです。現在も公開状態か確認し、非公開にする必要があればGitHubの設定でPrivateへ変更します。アップロード前に秘密情報が含まれていないか確認します。

## 6. WordPressサイトの公開とバックアップ

- GitHub PagesではPHPやデータベースが動かないため、WordPressをそのまま公開できません。静的サイトとして公開するには、静的HTMLへの書き出しが必要です。
- 記事、設定、メディアを含むバックアップはGitHubだけでは完結しません。XServerのバックアップ機能やUpdraftPlusなどを別途利用します。
- 子テーマのコードだけを管理する場合も、アップロード前に秘密情報がないか確認します。

## 7. XServer上の非公開Git保管庫（研修システム用）

別の作業記録では、XServerのWeb公開領域の外に、SSH経由で利用するbareリポジトリを作成済みです。

```text
/home/xs010874/private-git/
└── training.git/
```

リポジトリ作成とbare状態の確認は成功し、Windowsから秘密鍵を指定した接続テストも成功したと記録されています。接続先は次のとおりです。

```text
ssh://xs010874@xs010874.xsrv.jp:10022/home/xs010874/private-git/training.git
```

記録上の秘密鍵の場所は`C:\Users\user\Downloads\xs010874.key`です。実際の保存場所が異なる場合は読み替えます。SourceTreeではOpenSSHを選び、この鍵とパスフレーズを設定してクローンする作業が未完了として記録されています。

### セキュリティ上の基本事項

- Git保管庫は`public_html`の外に置く。
- SSHは公開鍵認証を使い、秘密鍵にはパスフレーズを設定する。
- 秘密鍵とGit保管庫のアクセス権を限定する。
- 初回SSH接続ではホスト鍵の指紋をXServer管理画面で照合する。
- 秘密情報をGitに登録せず、別途定期バックアップを取る。

## 8. TortoiseGitとエクスプローラーのアイコン

TortoiseGitは、Gitの状態をWindowsエクスプローラー上に表示する追加ソフトです。一般的なアイコンの例は次のとおりです。

- 緑のチェック：変更なし・正常
- 赤い「!」：変更あり
- 青い「+」：新規ファイル

Windows 11ではOneDriveなど別のアプリがアイコン表示枠を使うため、TortoiseGitのアイコンが見えない場合があります。アイコンが表示されなくても、Gitの履歴管理には影響しません。

作業記録では、TortoiseGit本体がインストール済みか確認できず、未導入の可能性が高いとされています。日本語化用Language Packのインストール失敗も記録され、本体とパックのバージョン違いや、Microsoft Visual C++ 2015–2022 Redistributableの不足が原因候補として挙げられています。

記録されている確認・導入手順：

1. Microsoft公式の64bit版Visual C++ Redistributable（`vc_redist.x64.exe`）をインストールする。
2. TortoiseGit本体（記録上のファイル名：`TortoiseGit-2.19.3.0-64bit.msi`）をインストールする。
3. Windowsを再起動する。
4. HPフォルダを右クリックし、「その他のオプションを確認」も含めてTortoiseGitの項目があるか確認する。
5. アイコンが表示されない場合は、TortoiseGitの「アイコンオーバーレイ」設定を確認する。
6. 日本語化パックは、本体の動作確認後に本体と合うバージョンを確認して扱う。

## 9. 作業状況と次の確認事項

| 項目 | 作業記録上の状況 | 次の確認・作業 |
|---|---|---|
| WordPress子テーマ`lightning-child` | GitHubへの登録完了 | リポジトリの公開範囲と登録内容を確認 |
| GitHubリポジトリ`HP` | Publicで作成されたとの記録 | 現在の公開設定を確認し、必要ならPrivateへ変更 |
| XServerの`training.git` | 作成済み。WindowsからのSSH接続テスト成功 | SourceTreeからクローン |
| TortoiseGit本体 | 導入状況未確認、未導入の可能性 | Visual C++ランタイムと本体の導入状況を確認 |
| エクスプローラーのメニュー・アイコン | 再起動後の表示は未確認 | 右クリックメニューとアイコンオーバーレイを確認 |
| Language Pack | インストール失敗の記録あり | 本体の動作後に対応バージョンを確認 |

> このまとめは、提供された2つの文書の内容を統合したものです。文中の手順や作業状況は、今回新たに実行・検証していません。
