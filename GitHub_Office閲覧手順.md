# GitHub上のOfficeファイルをブラウザで閲覧する方法

作成日：2026年12月18日

## 1. 概要

MicrosoftのOffice Online Viewerを利用すると、GitHub上に公開されたOfficeファイルを、PCに保存してOfficeアプリを起動することなくブラウザで閲覧できる。

基本的には、次のURLの末尾に対象ファイルの直接取得用URL（Raw URL）を付けるだけである。

```text
https://view.officeapps.live.com/op/view.aspx?src=
```

## 2. 対応ファイル

| アプリケーション | 主な拡張子 | 閲覧 |
| --- | --- | --- |
| PowerPoint | .pptx / .ppt | 対応 |
| Excel | .xlsx / .xls | 対応 |
| Word | .docx / .doc | 対応 |

ExcelやWordも同じURL形式で閲覧できる。基本的には閲覧用であり、元ファイルを編集する機能ではない。マクロの実行やデスクトップ版Officeと完全に同じ表示は期待しないこと。

## 3. PowerPointファイルの閲覧手順

以下のURLは説明用の架空のリポジトリを使用した例である。

### 手順1：GitHubで対象ファイルを開く

リポジトリを開き、対象のPowerPointファイルを選択する。

通常のGitHubファイルページの例：

```text
https://github.com/example/sample/blob/main/docs/manual.pptx
```

### 手順2：Raw URLを取得する

ファイル画面の「Raw」または「Download raw file」に相当するリンクのアドレスをコピーする。ボタンの名称や配置はGitHubの画面によって異なる。

直接取得用URLの例：

```text
https://raw.githubusercontent.com/example/sample/main/docs/manual.pptx
```

通常のURLはGitHubのHTMLページを指す。一方、Raw URLはファイル本体を指す。Office Online Viewerには原則として後者を渡す。

### 手順3：閲覧用URLを作成する

Office Online ViewerのURLの末尾にRaw URLを連結する。

```text
https://view.officeapps.live.com/op/view.aspx?src=https://raw.githubusercontent.com/example/sample/main/docs/manual.pptx
```

単純なURLでは上記の形式で利用できる場合がある。より確実な方法は、srcに渡すRaw URL全体をURLエンコードすることである（第6章参照）。

### 手順4：ブラウザで開く

作成したURLをChromeやEdgeのアドレスバーに貼り付け、Enterキーを押す。ファイルが取得できれば、ブラウザ上にスライドが表示される。

## 4. Excel・Wordの場合

PowerPointと手順は同じである。対象ファイルのRaw URLだけを変更する。

### Excel

```text
https://view.officeapps.live.com/op/view.aspx?src=https://raw.githubusercontent.com/example/sample/main/docs/report.xlsx
```

### Word

```text
https://view.officeapps.live.com/op/view.aspx?src=https://raw.githubusercontent.com/example/sample/main/docs/manual.docx
```

## 5. Markdownへの閲覧リンクの記載

README.mdや技術資料に閲覧用リンクを記載しておくと便利である。

```markdown
- [PowerPoint資料を閲覧](https://view.officeapps.live.com/op/view.aspx?src=https://raw.githubusercontent.com/example/sample/main/docs/manual.pptx)
- [Excel資料を閲覧](https://view.officeapps.live.com/op/view.aspx?src=https://raw.githubusercontent.com/example/sample/main/docs/report.xlsx)
- [Word資料を閲覧](https://view.officeapps.live.com/op/view.aspx?src=https://raw.githubusercontent.com/example/sample/main/docs/manual.docx)
```

mainブランチを指定すると、同じパスのファイルを更新した場合もリンクを使い続けられる。ただしキャッシュにより更新が即時反映されない場合がある。特定の版を固定したい場合は、ブランチ名の代わりにコミットハッシュを指定する。

## 6. Pythonによる閲覧用URLの作成（補足）

日本語ファイル名、空白、クエリ文字列などが含まれる場合はURLエンコードが重要になる。Python標準ライブラリの urllib.parse.quote を使用できる。

```python
from urllib.parse import quote

raw_url = "https://raw.githubusercontent.com/example/sample/main/docs/manual.pptx"
base_url = "https://view.officeapps.live.com/op/view.aspx?src="

viewer_url = base_url + quote(raw_url, safe="")
print(viewer_url)
```

出力例：

```text
https://view.officeapps.live.com/op/view.aspx?src=https%3A%2F%2Fraw.githubusercontent.com%2Fexample%2Fsample%2Fmain%2Fdocs%2Fmanual.pptx
```

追加ライブラリのインストールは不要である。コピーしたRaw URLをそのまま入力し、srcの値としてエンコードする。

## 7. 利用条件と注意事項

| 項目 | 内容 |
| --- | --- |
| Publicリポジトリ | 認証なしでファイルを取得できれば利用可能 |
| Privateリポジトリ | 通常は利用不可。GitHubへのログイン状態はMicrosoft側に引き継がれない |
| Officeのインストール | 閲覧のためには原則不要 |
| インターネット接続 | 必要 |
| ファイルサイズ | 大きいファイルは表示できない場合がある |
| 編集 | この方法は閲覧用 |

### 機密情報の取り扱い

Microsoft側のサーバーがGitHubからファイルを取得して表示する仕組みである。ファイルがキャッシュされる可能性もあるため、保存期間や削除の即時反映は保証できない。

社内資料、顧客情報、設備情報などの非公開資料を閲覧する目的でリポジトリを公開したり、認証トークンをURLに含めたりしてはならない。非公開資料には、組織で許可されたOneDriveやSharePoint、ローカルOfficeなどを利用する。

## 8. 閲覧できない場合の確認事項

1. 通常のGitHubページではなくRaw URLを使用しているか。
2. Raw URLをシークレットウィンドウで開き、ログインせずにファイルを取得できるか。
3. ブランチ名、フォルダ名、ファイル名が正しいか。
4. srcの値をURLエンコードしているか。
5. ファイルが破損していないか、パスワード保護されていないか。
6. ファイルサイズや複雑なOffice機能に起因する問題がないか。
7. Office Online Viewer側で一時的な障害が発生していないか。

外部サービスであるため、将来にわたる提供や動作は保証されない。重要な公開資料には元ファイルへのリンクやPDF版も用意するとよい。

## 9. まとめ

GitHub上の公開Officeファイルは、Office Online ViewerのURLにRaw URLを指定することでブラウザから閲覧できる。PowerPointだけでなくExcel、Wordにも同じ方法を適用できる。

README.mdなどに閲覧用リンクを用意しておくと、公開技術資料へのアクセスが容易になる。ただし、非公開資料にはこの方法を使用しないこと。

## 10. 参考情報

- [Microsoft Q&A：Office Online Viewerの利用条件](https://learn.microsoft.com/en-us/answers/questions/5191451/what-is-the-status-of-view-officeapps-live-com)
- [Office Web ビューアー：Word・Excel・PowerPointの閲覧方法](https://webbibouroku.com/Blog/Article/view-office-documents-online)
- [Office Web Apps Viewer：対応ファイル形式](https://xtai-umd.github.io/docs-viewer-demo/office.html)

本資料は公開情報と提示されたPowerPointの利用方法を基に作成した。Excel・Wordを含む実ファイルのブラウザ表示試験は実施していない。
