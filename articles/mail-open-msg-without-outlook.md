---
title: "Outlook なしで .msg ファイルと winmail.dat を開く方法（Python／添付ファイルも取り出せる）"
emoji: "📧"
type: "tech"
topics: ["python", "outlook", "msg", "windows", "メール"]
published: true
---

> **開示:** 記事の最後で紹介する [Mail File Viewer](https://apps.microsoft.com/detail/9P69J3P6CNSR?cid=zenn) は筆者が開発している Windows アプリです（基本機能は無料、Pro は買い切り 4.99 ドル）。アプリの画面は英語です。また、本記事は生成 AI の支援を受けて執筆しています。コードは実際に実行して確認しています。Python の方法はアプリなしで使えます。

取引先から `見積書.msg` が転送されてきたのに、Outlook が入っていないのでダブルクリックしても開けない。あるいは、届いたメールの添付ファイルが `winmail.dat` という見慣れないファイル 1 つだけで、どのアプリでも開けない。どちらもよくある相談です。

この 2 つはどちらも Outlook が作るファイルで、中身は普通のメール（差出人、本文、添付ファイル）です。Outlook がなくても取り出せます。

## まず、どのファイルかを確認する

| ファイル | 中身 | 先頭のバイト |
|---|---|---|
| `.msg` | Outlook のメール 1 通をファイルに保存したもの | `D0 CF 11 E0`（`.doc` と同じ古い Office の入れ物） |
| `winmail.dat` / `ATT00001.dat` | Outlook の書式と添付ファイルを 1 つにまとめたもの（TNEF 形式） | `78 9F 3E 22` |
| `.eml` | 標準的なメール形式。Outlook 以外のメールソフトの多くが使う | テキスト（`From:`、`Subject:` など） |

`.eml` はメモ帳で開けば読めますが、`.msg` と `winmail.dat` はバイナリなので文字化けしたように見えます。

**winmail.dat ができる理由:** 送信者が Outlook でメッセージ形式を「リッチテキスト」にしていると、Outlook は書式と添付ファイルを `winmail.dat` にまとめて送ります。これを展開できるのは Outlook だけなので、Gmail などで受け取ると添付ファイルが消えたように見えます。同じ相手から何度も届くなら、Outlook の「ファイル」>「オプション」>「メール」でメッセージの作成形式を HTML にしてもらうのが根本的な対策です。すでに届いたファイルは、以下の方法で開けます。

## 方法 1: Python で .msg を読む

[extract-msg](https://pypi.org/project/extract-msg/) を使うと、Outlook なしで .msg を読めます（`pip install extract-msg`）。次のスクリプトはヘッダーと本文を表示し、書式付きの本文を `message.html` に、添付ファイルを `attachments` フォルダーに保存します。

```python
import sys
from pathlib import Path

import extract_msg
from extract_msg.enums import ErrorBehavior
from olefile.olefile import OleFileError


def open_msg(path):
    try:
        return extract_msg.openMsg(path)
    except OleFileError:  # 変換ツールが作った .msg は厳密チェックで弾かれることがあるので緩めて再試行
        return extract_msg.openMsg(path, errorBehavior=ErrorBehavior.OLE_DEFECT_INCORRECT)


def read_msg(path, out_dir="attachments"):
    with open_msg(path) as msg:
        print("From:   ", msg.sender)
        print("To:     ", msg.to)
        print("Date:   ", msg.date)
        print("Subject:", msg.subject, "\n")
        print(msg.body or "(no plain-text body)")
        if msg.htmlBody:
            Path("message.html").write_bytes(msg.htmlBody)

        Path(out_dir).mkdir(exist_ok=True)
        for att in msg.attachments:
            name = att.longFilename or att.shortFilename or "attachment.bin"
            if not isinstance(att.data, bytes):  # メールに添付されたメールなど、普通のファイルでないもの
                print("skipped:", name)
                continue
            Path(out_dir, Path(name).name).write_bytes(att.data)
            print(f"saved {name} ({len(att.data):,} bytes)")


if __name__ == "__main__":
    read_msg(sys.argv[1])
```

架空の内容で作ったテスト用メールで `python read_msg.py kickoff.msg` を実行した結果です。

```
From:    Maya Chen <maya.chen@harborpine.example>
To:      Daniel Ortiz <daniel.ortiz@harborpine.example>; Priya Nair <priya.nair@harborpine.example>
Date:    2026-03-09 21:42:00+07:00
Subject: Riverside Library renovation – kickoff on Thursday

(no plain-text body)
saved logo.png (7,407 bytes)
saved Kickoff agenda.pdf (847 bytes)
saved Budget 2026.csv (73 bytes)
saved Reading room.jpg (993,969 bytes)
```

試してわかった注意点:

- **再試行の部分は必要です。** テスト用の .msg は Outlook ではなく .msg 生成ライブラリで作ったもので、extract-msg の標準の厳密モードでは `OleFileError: incorrect OLE sector index for empty stream` で開けませんでした。緩いモードで再試行すると、添付ファイルも含めて問題なく読めました。
- **本文が HTML しかないことがあります。** このメールにはプレーンテキスト版がなかったので、`message.html` をブラウザーで開いて読みます。
- **本文中の画像も添付ファイルとして出てきます。** `logo.png` はメール本文に埋め込まれたロゴです。HTML 側は `cid:...` で参照しているので、ブラウザーではその部分が画像切れになります。
- **日時は PC のタイムゾーンに変換されます。** UTC−5 の 9:42 に送られたメールが、UTC+7 の筆者の PC では 21:42 と表示されました。日本の PC なら 23:42+09:00 になるはずです。

## 方法 2: Python で winmail.dat を展開する

TNEF の展開には [tnefparse](https://pypi.org/project/tnefparse/) を使います。リッチテキスト（RTF）の本文を展開するには `compressed_rtf` も必要なので、一緒に入れておきます。

```
pip install tnefparse compressed_rtf
```

添付ファイルだけでよければ、コマンド 1 行で済みます: `tnefparse -a winmail.dat`。本文も保存したい場合は次のスクリプトを使います。

```python
import sys
from pathlib import Path

from tnefparse import TNEF


def unpack_winmail(path, out_dir="winmail_out"):
    tnef = TNEF(Path(path).read_bytes())
    out = Path(out_dir)
    out.mkdir(exist_ok=True)

    if tnef.htmlbody:  # Outlook が本文も入れている場合
        html = tnef.htmlbody
        (out / "body.html").write_bytes(html.encode("utf-8") if isinstance(html, str) else html)
    elif tnef.rtfbody:
        (out / "body.rtf").write_bytes(tnef.rtfbody)  # Word などの RTF 対応エディターで開く

    for i, att in enumerate(tnef.attachments, 1):
        if getattr(att, "embed", None) is not None:  # 中に入った Outlook アイテム（ファイルではない）
            print(f"skipped embedded Outlook item #{i}")
            continue
        name = Path(att.long_filename() or f"attachment{i}.bin").name
        (out / name).write_bytes(att.data)
        print(f"saved {name} ({len(att.data):,} bytes)")


if __name__ == "__main__":
    unpack_winmail(sys.argv[1])
```

サンプルの winmail.dat 3 種類で試しました。画像・ブックマークファイル・RTF 本文が入ったもの、HTML 本文だけのもの、画像・RTF 本文に加えて Outlook アイテムが 2 つ入ったものです。添付ファイルはすべて元のファイル名で取り出せました。Outlook アイテムをあえてスキップしているのは、`tnefparse -a` だとどれも `Untitled Attachment` という名前で書き出され、2 つ目が 1 つ目を上書きしてしまうためです。

なお、日本語のファイル名が入った winmail.dat は手元にサンプルがなく、試せていません。

**winmail.dat がまだ .eml の中にある場合** は、Python の標準ライブラリだけで先に取り出せます。

```python
from email import policy
from email.parser import BytesParser

with open("message.eml", "rb") as f:
    msg = BytesParser(policy=policy.default).parse(f)
for part in msg.iter_attachments():
    with open(part.get_filename() or "attachment.bin", "wb") as out:
        out.write(part.get_payload(decode=True))
```

winmail.dat を添付したテスト用 .eml で試したところ、保存された winmail.dat は元のファイルとバイト単位で一致しました。

**オンライン変換サービス** でも開けますが、添付ファイルを含むメール全体を素性のわからないサイトにアップロードすることになります。契約書や請求書なら、手元で完結する方法をおすすめします。

## 方法 3: メールソフトのように表示できるアプリ

[Mail File Viewer](https://apps.microsoft.com/detail/9P69J3P6CNSR?cid=zenn) は .msg（リッチテキストだけで保存されたものを含む）、.eml、.emlx、.mbox のメールボックス全体、winmail.dat を開けます。本文は送られたときの書式のまま画像付きで表示され、差出人・宛先・CC・日時・添付ファイルが上部にまとめて表示されます。上と同じテスト用メールを開いた画面です。

![Mail File Viewer でテスト用の .msg を開いた画面](https://xietoutou.github.io/plainkit/mail-file-viewer/img/screenshot1.jpg)

添付ファイルはクリックで開くか、好きな場所に保存できます。メールに付いてきた winmail.dat は自動で展開され、メールに添付されたメールも同じウィンドウで開けます。インターネット上の画像は許可するまで読み込まれず、メール内のスクリプトは実行されません。ここまでは無料で、アカウント登録もアップロードもありません。

Pro（買い切り 4.99 ドル）では、メールの PDF 保存（1 通でも数百通まとめてでも）、選択したメールの添付ファイルの一括保存、mbox 内のメールの .eml 保存、全文検索、メール一覧の CSV 書き出しが使えます。

## まとめ

- `.msg`（先頭 `D0 CF 11 E0`）: extract-msg で読む。開けなければ緩いモードで再試行。
- `winmail.dat` / `ATT00001.dat`（先頭 `78 9F 3E 22`）: `tnefparse -a winmail.dat` で添付ファイルを取り出す。
- `.eml`（テキスト）: Python 標準の `email` モジュールで読める。
- 同じ相手から毎回 winmail.dat が届くなら、HTML 形式で送ってもらう。
