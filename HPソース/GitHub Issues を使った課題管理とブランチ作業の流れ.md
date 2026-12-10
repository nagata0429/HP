
# GitHub Issues を使った課題管理とブランチ作業の流れ

この手順書では、GitHub で課題を管理し、Issue からブランチを作って編集し、Pull Request（PR）経由でマージする流れを説明します。

## 使用するツール

- **GitHub**：会社全体のコード管理、Issue の管理、Pull Request のレビューとマージ
- **SourceTree**：変更履歴の確認、ブランチ切り替え、コミット、Push
- **Visual Studio Code**：プログラムの編集

## 全体の流れ

```text
Issue を作成
  → Issue からブランチを作成
  → SourceTree でブランチを取得・切り替え
  → VS Code で編集
  → SourceTree で Commit・Push
  → GitHub で Pull Request を作成
  → レビュー
  → Pull Request を Merge
  → Issue の完了を確認
```

## 1. Issue で課題を管理する

1. 対象リポジトリの **Issues** を開きます。
2. **New issue** を押し、テンプレートがあれば課題に合うものを選びます。なければ **Open a blank issue** を選びます。
3. 内容が伝わるタイトルと本文を書きます。
4. 必要に応じて担当者、ラベル、マイルストーン、Project を設定します。
5. **Submit new issue** で登録します。

### タイトル例

- `ログイン画面にパスワードリセットを追加する`
- `CSV出力で日本語が文字化けする`
- `セットアップ手順をREADMEに追記する`

### Issue 本文のひな形

```markdown
## 背景
なぜこの作業が必要か

## やること
- [ ] 変更する内容
- [ ] 確認する内容

## 完了条件
どうなれば完了か

## 参考情報
関連Issue、画面、ログ、資料など
```

バグ報告の場合は、再現手順、期待する結果、実際の結果、利用環境も書きます。

### Issue の項目の使い分け

- **Assignees（担当者）**：誰が作業を進めるか
- **Labels（ラベル）**：課題の種類や性質。例：`bug`、`enhancement`、`documentation`、`needs-triage`
- **Milestones（マイルストーン）**：リリースや期限のある課題のまとまり。例：`v1.2`
- **Projects**：複数の Issue や Pull Request の優先順位・進捗を一覧する場所

進行状況は Project の Status で管理し、ラベルは分類に使うと、同じ情報を二重に更新しにくくなります。

## 2. Issue #5 からブランチを作る

画像の Issue #5 では、右側の **Development → Create a branch** が使えます。

1. Issue #5 の右側にある **Create a branch** をクリックします。
2. ブランチ名を入力します。例：

   ```text
   issue-5-try-change
   ```

3. 対象リポジトリを確認します。
4. **Create branch** を押します。

Issue から作成したブランチは、その Issue と紐づきます。そこから Pull Request を作成すると、Issue にも自動でリンクされます。

> **Create a branch** が使えない場合は、リポジトリへの書き込み権限を管理者に確認してください。

## 3. SourceTree でブランチを取得・切り替える

### SourceTree にリポジトリが登録済みの場合

1. SourceTree で対象リポジトリを開きます。
2. **Fetch** を押して、GitHub 上に作成したブランチを取得します。
3. ブランチ一覧から `origin/issue-5-try-change` のようなブランチを探します。
4. そのブランチをチェックアウトします。ローカルブランチ作成の確認が出た場合は作成して切り替えます。

### SourceTree にリポジトリが未登録の場合

1. GitHub のリポジトリで **Code** を押し、HTTPS または SSH の URL をコピーします。
2. SourceTree の **Clone** を選び、URL とローカル保存先を指定して Clone します。
3. Clone 後に **Fetch** を押します。
4. 上記の手順で `issue-5-try-change` をチェックアウトします。

作業を始める前に、SourceTree で現在のブランチ名が `issue-5-try-change` になっていることを確認してください。`main` など既定ブランチのまま編集・コミットしないようにします。

## 4. VS Code で編集する

1. SourceTree からリポジトリを開くか、VS Code の **ファイル → フォルダーを開く** で Clone したフォルダーを開きます。
2. VS Code で対象ファイルを編集し、保存します。
3. SourceTree に戻り、変更されたファイルと差分を確認します。

## 5. SourceTree で Commit・Push する

1. SourceTree でコミットするファイルを選びます。
2. 変更内容が分かるコミットメッセージを入力します。例：

   ```text
   Issue #5: お試し変更を追加
   ```

3. **Commit** を押します。
4. 続けて **Push** を押し、GitHub の `issue-5-try-change` に変更を送ります。

- **Commit**：変更をローカルの履歴に記録する
- **Push**：ローカルのコミットを GitHub に送る

Push しただけでは、変更は `main` などの既定ブランチには入りません。

## 6. GitHub で Pull Request を作成する

Push 後、GitHub のリポジトリを開きます。作業ブランチについて案内が表示されない場合は、**Pull requests → New pull request** を選びます。

ブランチの指定を確認します。

- **base**：変更を取り込む先。会社で指定されたブランチ（多くの場合 `main`）
- **compare**：今回作業したブランチ（`issue-5-try-change`）

PR の説明には、変更点と確認してほしいことを書きます。マージと同時に Issue #5 を完了扱いにする場合は、本文に `Closes #5` を含めます。

```markdown
Closes #5

お試し変更を追加しました。
確認内容：画面で変更が反映されること
```

`Closes #5` により、その PR がマージされたときに Issue #5 が自動で閉じられます。Issue を開いたままにしたい場合は、この行を付けず、必要に応じて PR と Issue を別途リンクします。

**Create pull request** を押して PR を作成します。

## 7. レビュー後にマージする

1. PR の **Files changed** で変更内容を確認します。
2. 会社で必要なレビューや自動チェックを完了させます。
3. 会社の運用に従い、承認された人が **Merge pull request** を押します。
4. `Closes #5` を記載した場合は、Issue #5 が閉じられたことを確認します。
5. SourceTree で **Fetch** し、作業ブランチが不要になったら削除します。

会社のリポジトリでは、既定ブランチに直接 Push するのではなく、**ブランチ → PR → レビュー → マージ**の手順にします。レビュー数や自動チェックなどのブランチ保護ルールにより、条件を満たすまでマージできないことがあります。

## 8. Projects で進捗を見る

会社全体や複数リポジトリをまたいで進捗を共有したい場合は、会社の Organization が管理する Project を使います。画像の Issue #5 は個人の Project に追加されているように見えるため、チーム共有用の Project を使う運用か確認してください。

最初の構成例：

- **Status**：`Todo` → `In Progress` → `In Review` → `Done`
- **Assignees**：担当者
- **Priority**：必要に応じて `High` / `Medium` / `Low`
- **Iteration**：スプリントや週単位で管理する場合

Board は進捗の見渡し、Table は一覧や絞り込みに向いています。

## 今回の Issue #5 のチェックリスト

- [ ] GitHub で Issue #5 を開く
- [ ] **Development → Create a branch** から `issue-5-try-change` を作る
- [ ] SourceTree で Fetch し、作業ブランチに切り替える
- [ ] VS Code で編集する
- [ ] SourceTree で差分を確認し、Commit・Push する
- [ ] GitHub で `base` と `compare` を確認して PR を作る
- [ ] レビュー・必要なチェックを完了する
- [ ] PR を Merge し、Issue #5 の状態を確認する

## 参考リンク

- [Issue を作成する](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-an-issue)
- [Issue からブランチを作成する](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-a-branch-for-an-issue)
- [Pull Request を作成する](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request)
- [Pull Request と Issue をリンクする](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)
- [GitHub Projects の概要](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects)
