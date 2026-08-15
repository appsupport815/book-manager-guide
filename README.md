# 📖 蔵書管理アプリ 公式初期設定・連携マニュアル

蔵書管理アプリをご利用いただきありがとうございます！  
本マニュアルでは、アプリの機能をフル活用するための以下の2つの初期設定手順をご案内します。

1. **[楽天ブックスAPIキーの取得（書籍の自動検索・表紙画像取得）](#1-楽天ブックスapi設定手順書籍検索)**
2. **[Googleスプレッドシート ＆ GAS連携（バックアップ・データ一括管理）](#2-googleスプレッドシート--gas設定手順バックアップ連携)**

---

## 1. 楽天ブックスAPI設定手順（書籍検索）

バーコードスキャンやISBN検索で本のタイトル・著者・書影（表紙画像）を自動取得するために必要です。  
※楽天IDがあれば **完全無料（約3分）** で取得できます。

```mermaid
flowchart LR
    A[Rakuten Developersへログイン] --> B[新規アプリ登録]
    B --> C[アプリIDをコピー]
    C --> D[アプリの設定画面に貼り付け]
```

### 📝 手順

1. **Rakuten Developers にアクセス**
   * ブラウザで [Rakuten Developers (楽天ウェブサービス)](https://webservice.rakuten.co.jp/) を開き、お持ちの楽天会員IDでログインします。

2. **アプリの新規登録**
   * 画面右上の **「アプリ登録」**（またはマイページの「＋新規アプリ登録」）をクリックします。
   * 以下の項目を入力します：
     * **アプリ名**: `蔵書管理`（任意の名前でOK）
     * **アプリURL**: `https://example.com`（ダミーURLやご自身のSNS等でOK）
   * 「規約に同意して新規アプリを作成」をクリックします。

3. **「アプリID」をコピー**
   * 発行された **「アプリID / デベロッパーID」**（英数字の文字列）をコピーします。

4. **アプリへ登録**
   * スマホの蔵書管理アプリを開き、**「設定」 > 「API設定」 > 「楽天アプリID」** に貼り付けて保存します。
   * 本の検索やバーコード読み取りができることを確認してください。

---

## 2. Googleスプレッドシート ＆ GAS設定手順（バックアップ連携）

登録した蔵書データをGoogleスプレッドシートにバックアップ・復元するための設定です。  
※パソコンのブラウザで作業することをおすすめします（約5分）。

```mermaid
flowchart TD
    A[1. スプレッドシート作成] --> B[2. 拡張機能 > Apps Scriptを開く]
    B --> C[3. 専用スクリプトを貼り付け]
    C --> D[4. 新しいデプロイ > ウェブアプリとして公開]
    D --> E[5. 初回アクセス承認を許可]
    E --> F[6. 発行されたWebアプリURLをアプリに設定]
```

---

### 📝 手順

#### ステップ 1: Googleスプレッドシートを作成
1. [Google スプレッドシート](https://sheets.new) を開き、新しいシートを作成します。
2. シート名を「**蔵書管理**」などに設定します。
3. 1行目（ヘッダー行）に、以下の英字を左から順に入力してください：

| 列 | ヘッダー名 (小文字・半角) | 説明 |
| :--- | :--- | :--- |
| **A1** | `isbn` | ISBNコード |
| **B1** | `title` | タイトル |
| **C1** | `author` | 著者 |
| **D1** | `publisher` | 出版社 |
| **E1** | `status` | 読書ステータス（未読/読書中/読了 など） |
| **F1** | `rating` | 評価・星の数 |
| **G1** | `memo` | メモ・感想 |
| **H1** | `imageUrl` | 表紙画像のURL |
| **I1** | `updatedAt` | 最終更新日時 |

---

#### ステップ 2: Apps Script (GAS) にコードを貼り付け
1. スプレッドシートのメニューバーから **「拡張機能」 > 「Apps Script」** をクリックします。
2. もともと書かれているコード（`function myFunction() { ... }`）をすべて消去します。
3. **以下のスクリプトをそのままコピーして貼り付け**ます。

```javascript
/**
 * 蔵書管理アプリ 同期用バックエンドスクリプト
 */

// データの読み込み・復元用 (GET)
function doGet(e) {
  try {
    const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
    const rows = sheet.getDataRange().getValues();
    if (rows.length <= 1) {
      return ContentService.createTextOutput(JSON.stringify({ status: "success", books: [] }))
        .setMimeType(ContentService.MimeType.JSON);
    }
    
    const headers = rows[0];
    const data = [];
    
    for (let i = 1; i < rows.length; i++) {
      const row = rows[i];
      const item = {};
      for (let j = 0; j < headers.length; j++) {
        item[headers[j]] = row[j];
      }
      data.push(item);
    }
    
    return ContentService.createTextOutput(JSON.stringify({ status: "success", books: data }))
      .setMimeType(ContentService.MimeType.JSON);
  } catch (err) {
    return ContentService.createTextOutput(JSON.stringify({ status: "error", message: err.toString() }))
      .setMimeType(ContentService.MimeType.JSON);
  }
}

// データの保存・バックアップ用 (POST)
function doPost(e) {
  try {
    const contents = JSON.parse(e.postData.contents);
    const books = contents.books || [];
    const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
    
    // 既存のデータ行をクリア（1行目のヘッダーは残す）
    const lastRow = sheet.getLastRow();
    if (lastRow > 1) {
      sheet.getRange(2, 1, lastRow - 1, sheet.getLastColumn()).clearContent();
    }
    
    // ヘッダーに対応する順序でデータを書き込み
    const headers = sheet.getRange(1, 1, 1, sheet.getLastColumn()).getValues()[0];
    const rows = books.map(book => {
      return headers.map(key => book[key] !== undefined ? book[key] : "");
    });
    
    if (rows.length > 0) {
      sheet.getRange(2, 1, rows.length, headers.length).setValues(rows);
    }
    
    return ContentService.createTextOutput(JSON.stringify({ status: "success", count: rows.length }))
      .setMimeType(ContentService.MimeType.JSON);
  } catch (err) {
    return ContentService.createTextOutput(JSON.stringify({ status: "error", message: err.toString() }))
      .setMimeType(ContentService.MimeType.JSON);
  }
}
```

4. 画面上部の **フロッピーディスクアイコン（💾 プロジェクトを保存）** をクリックします。

---

#### ステップ 3: ウェブアプリとして公開（デプロイ）
1. 画面右上の **「デプロイ」 > 「新しいデプロイ」** をクリックします。
2. 左側の歯車マーク（種類の選択）をクリックし、**「ウェブアプリ」** を選択します。
3. 設定項目を以下のように指定します：
   * **説明**: `蔵書同期API`（任意）
   * **次のユーザーとして実行**: **「自分」**
   * **アクセスできるユーザー**: **「全員 (Anyone)」** ⚠️ **※必ず「全員」を選択してください**
4. 右下の **「デプロイ」** ボタンをクリックします。

---

#### ステップ 4: 初回のアクセス承認（Googleの警告の進め方）

初回デプロイ時、Googleのアクセス承認画面が表示されます。

```mermaid
flowchart TD
    A[「アクセスを承認」をクリック] --> B[ご自身のGoogleアカウントを選択]
    B --> C["警告：Google hasn't verified this app<br>（左下の「詳細 / Advanced」をクリック）"]
    C --> D["最下部の「〇〇（安全ではないページ）に移動」をクリック"]
    D --> E[「許可」をクリックして完了]
```

> [!NOTE]
> **「このアプリは Google で確認されていません」という警告について**  
> ご自身で作成されたスクリプトであるため警告が表示されます。セキュリティ上の問題はありませんので、**「詳細」 > 「安全ではないページに移動」 > 「許可」** の順に進めてください。

---

#### ステップ 5: WebアプリURLをスマホアプリに設定
1. デプロイ完了後に表示される **「ウェブアプリ URL」**（`https://script.google.com/macros/s/.../exec`）をコピーします。
2. スマホの蔵書管理アプリを開き、**「設定」 > 「クラウドバックアップ」 > 「GAS Web API URL」** に貼り付けて保存します。
3. **「今すぐバックアップ」** をタップして、スプレッドシートにデータが書き込まれれば設定完了です！🎉

---

## 3. よくある質問・トラブルシューティング

> [!WARNING]
> ### Q. スプレッドシートにデータが同期されずエラーになる
> * **アクセス権限の確認**: デプロイ時の「アクセスできるユーザー」が「全員」になっているかご確認ください。「自分のみ」の場合、スマホアプリからの通信が拒否されます。
> * **スクリプト修正後の再デプロイ**: GASコードを書き換えた後は、「デプロイを管理」からバージョンを「新バージョン」にして再デプロイする必要があります。

> [!IMPORTANT]
> ### Q. 楽天ブックスで検索しても本が表示されない
> * コピーした楽天アプリIDの前後に、余計な空白（スペース）が入っていないかご確認ください。
> * 絶版書籍や一部の専門書・同人誌などは楽天ブックスにデータがない場合があります。その場合は手動登録をご利用ください。

> [!TIP]
> ### Q. 機種変更時のデータ引き継ぎはどうすればいいですか？
> 古い端末で「今すぐバックアップ」を実行後、新しい端末で同じGAS WebアプリURLを設定して「スプレッドシートから復元（インポート）」を実行するだけで、簡単にデータを引き継げます。
