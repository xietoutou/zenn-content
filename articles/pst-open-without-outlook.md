---
title: "Outlook なしで .pst / .ost ファイルを開いてメールを取り出す方法（readpst・Python）"
emoji: "📮"
type: "tech"
topics: ["python", "outlook", "pst", "wsl", "メール"]
published: true
---

> **開示:** 記事の最後で紹介する [PST Reader](https://apps.microsoft.com/detail/9P2QG8Z9NV66?cid=zenn) は筆者が開発している Windows アプリです（ファイルを開く・読む・添付ファイルを 1 つずつ保存するのは無料、フォルダーごとのエクスポートなどは Pro で買い切り 4.99 ドル）。アプリの画面は英語です。また、本記事は生成 AI の支援を受けて執筆しています。コマンドとコードは実際に実行して確認しています。それ以外の方法はすべて無料です。

古い PC のバックアップや前の職場のデータから `archive.pst` が出てきたけれど、今の PC には Outlook が入っていない。ダブルクリックしても何も起きない。そんなときの話です。

`.pst` はフォルダーとメールを 1 つにまとめたファイルで、形式は公開されています（MS-PST）。Outlook がなくても無料のツールで中身を取り出せます。

手元で試したい方は、[架空のメール 70 通が入ったサンプル PST](https://xietoutou.github.io/plainkit/samples/brightline-studio.pst)（1 MB）をどうぞ。以下の結果はすべてこのファイルで確認したものです。

## .pst と .ost の違い

- **.pst**: 自分でアーカイブやエクスポートをしたメール。単体で完結しています。
- **.ost**: Exchange や Microsoft 365 のメールボックスを Outlook がオフライン用にコピーしたもの。作成したプロファイルの中でしか使われず、別の PC の .ost を Outlook に追加することはできません。アカウントがまだ使えるなら、サインインし直すのがいちばん簡単です。アカウントがもうない場合は、以下のツールで .ost も読めます。

## 方法 1: Outlook がある場合

従来の Outlook なら「ファイル」>「開く/エクスポート」>「Outlook データ ファイルを開く」で .pst をフォルダー一覧に追加できます。読むだけならこれで十分ですが、Thunderbird など他のメールソフトが取り込める `.mbox` や `.eml` には書き出せません。（この方法は今回は試していません。）

## 方法 2: readpst（Linux、または Windows の WSL）

libpst の `readpst` は、.pst / .ost を丸ごと mbox や eml に変換するコマンドです。Windows では WSL 上で動かします（未導入なら `wsl --install`）。Ubuntu で次のように実行します。

```bash
sudo apt install pst-utils
cd "/mnt/c/Users/you/Downloads"
mkdir mbox_out eml_out

# フォルダーごとに mbox を 1 つ、フォルダー構成を保ったまま
readpst -r -j 0 -o mbox_out brightline-studio.pst

# メール 1 通ごとに .eml を 1 つ
readpst -e -j 0 -o eml_out brightline-studio.pst
```

Ubuntu 22.04 で入るのは libpst 0.6.76 でした。1 つ目のコマンドはサンプルで 0.5 秒もかからず、`mbox_out/Brightline Studio – Maya/Inbox/mbox`（22 通）、`.../Sent Items/mbox` などを書き出します。合計 69 通で、添付ファイル、Cc、本文中の画像も残っていました。注意点が 2 つあります。

- **`-j 0` を必ず付ける。** readpst は既定でフォルダーを並列処理します。筆者の 16 スレッドの PC では、`-e` で書き出されたのが 69 通中 44〜48 通（実行ごとに違う数）で、`-r` でも 1 回だけ 63 通になりました。手がかりは進捗表示の「items skipped」だけで、見落としがちです。`-j 0` を付けると毎回 69 通すべて出力されました。
- **「削除済みアイテム」は出力されない。** 含めたいときは `-D` を付けます（70 通になります）。

## 方法 3: Windows の Python だけで（WSL なし）

[libpff-python](https://pypi.org/project/libpff-python/) は別の PST/OST リーダー libpff の Python バインディングで、Windows でも `pip install libpff-python` で入ります（筆者の環境では Python 3.11 にバージョン 20261030 が入りました）。メールの生のプロパティを返すので、次のスクリプトで 1 通ずつメールを組み立て直し、フォルダーごとに `.mbox` を書き出します。

```python
# pst_to_mbox.py: save the emails in every folder of a .pst/.ost file as .mbox files
# pip install libpff-python     usage: python pst_to_mbox.py "Old Mail.pst" out
import mailbox, os, re, sys
from datetime import timezone
from email.message import EmailMessage
from email.utils import format_datetime, formataddr
from pathlib import Path

import pypff


def props(item, i=0):  # the item's MAPI properties as {tag: entry}
    if item.number_of_record_sets <= i:
        return {}
    return {e.entry_type: e for e in item.get_record_set(i).entries}


def text(p, tag):
    try:
        return (p[tag].data_as_string or "").replace("\r", " ").replace("\n", " ")
    except (KeyError, IOError, ValueError):
        return ""


def to_email(m):
    p, msg = props(m), EmailMessage()
    msg["Subject"] = text(p, 0x0037)
    msg["From"] = formataddr((text(p, 0x0C1A), text(p, 0x5D01) or text(p, 0x0C1F)))
    r = m.recipients
    people = [props(r, i) for i in range(r.number_of_record_sets if r else 0)]
    for kind, header in ((1, "To"), (2, "Cc")):
        addrs = [formataddr((text(x, 0x3001), text(x, 0x39FE) or text(x, 0x3003)))
                 for x in people if 0x0C15 in x and x[0x0C15].data_as_integer == kind]
        if addrs:
            msg[header] = ", ".join(addrs)
    if when := m.client_submit_time or m.delivery_time:  # stored in UTC
        msg["Date"] = format_datetime(when.replace(tzinfo=timezone.utc))
    if message_id := text(p, 0x1035):
        msg["Message-ID"] = message_id

    msg.set_content((m.plain_text_body or b"").decode("utf-8", "replace"))
    if m.html_body:
        cp = p[0x3FDE].data_as_integer if 0x3FDE in p else 65001  # code page of the HTML
        try:
            html = m.html_body.decode(f"cp{cp}")
        except (LookupError, UnicodeDecodeError):
            html = m.html_body.decode("utf-8", "replace")
        msg.add_alternative(html, subtype="html")

    for a in m.attachments:
        if a.size:  # skips messages attached inside messages
            ap = props(a)
            mtype, _, sub = (text(ap, 0x370E) or "application/octet-stream").partition("/")
            cid = text(ap, 0x3712)  # set for pictures shown inside the HTML
            msg.add_attachment(a.read_buffer(a.size), maintype=mtype, subtype=sub or "octet-stream",
                               filename=text(ap, 0x3707) or text(ap, 0x3704) or "attachment",
                               cid=f"<{cid.strip('<>')}>" if cid else None)
    return msg


def export(folder, out, depth=0):
    total = 0
    for sub in folder.sub_folders:
        print("  " * depth + f"{sub.name}: {sub.number_of_sub_messages} items")
        name = re.sub(r'[<>:"/\\|?*]', "_", sub.name or "folder")
        mails = []
        for m in sub.sub_messages:
            if text(props(m), 0x001A).startswith("IPM.Note"):  # emails only
                try:
                    mails.append(to_email(m))
                except Exception as err:  # keep going past a damaged item
                    print("  " * depth + f"  skipped one item: {err}")
        if mails:
            out.mkdir(parents=True, exist_ok=True)
            box = mailbox.mbox(out / f"{name}.mbox")
            for msg in mails:
                box.add(msg)
            box.close()
        total += len(mails) + export(sub, out / name, depth + 1)
    return total


pst = pypff.file()
pst.open(os.path.abspath(sys.argv[1]))  # libpff on Windows needs backslashes
print("emails saved:", export(pst.get_root_folder(), Path(sys.argv[2])))
```

`python pst_to_mbox.py brightline-studio.pst out` を実行すると、フォルダー構成と件数を表示しながら、70 通すべて（削除済みアイテムを含む）を `out\Top of Personal Folders\Inbox.mbox` などに保存します。Python 標準の `mailbox` モジュールで読み戻して readpst の出力と比べたところ、メール・日時・添付ファイル 18 個がすべて一致し、添付のバイト数も同じでした。

試してわかったこと:

- **パスの区切り。** Windows 版 libpff は `C:/Data/old.pst` のようなスラッシュ区切りのパスを開けませんでした。スクリプトでは `os.path.abspath` でバックスラッシュに直しています。
- **コピーではなく組み立て直し。** 元の `Received:` ヘッダーなどは残りません。連絡先・予定表のアイテムと、メールに添付されたメールは対象外です。
- 実在のデータの 14 MB の PST（71 通）と、Outlook 2013 以降の形式の .ost 2 つでも試し、件数は readpst と一致しました（readpst が .ost のルートに空のアイテムを 1 つ書き出した分を除く）。パッケージ自体はアルファ版扱いなので、自分のファイルでも件数を確かめてください。

## 方法 4: メールソフトのように開けるアプリ

[PST Reader](https://apps.microsoft.com/detail/9P2QG8Z9NV66?cid=zenn) は、.pst（現行の Unicode 形式と古い ANSI 形式）と .ost を、Outlook もメールアカウントもない Windows PC で開けます。フォルダーツリーが件数付きで表示され、メールは書式・画像付きで、From/To/Cc・日時・添付ファイルと一緒に読めます。ファイルは読むだけで一切変更せず、Outlook が起動中でも開けます。フォルダーを 1 つずつ読み込むので大きなファイルも速く、筆者のノート PC では 3.1 GB・62,600 通の PST が 0.2 秒で開き、全フォルダーの一覧表示に 1.8 秒、全文検索に 2.7 秒、メモリ使用量は最大 433 MB でした。

![PST Reader showing the sample PST](https://xietoutou.github.io/plainkit/pst-reader/img/screenshot1.jpg)

ファイルを開く、フォルダーを見る、メールを読む、添付ファイルを 1 つずつ開く・保存する、差出人と件名で検索する、までは無料で制限なしです。インターネット上の画像は許可するまで表示されず、スクリプトは実行されず、何もアップロードされません。

Pro（買い切り 4.99 ドル）では、フォルダーをサブフォルダーごと .eml・.mbox・PDF として構成を保ったまま書き出せます。ほかに、選んだメールを PDF・.eml・1 つの .mbox に保存、添付ファイルの一括保存、全フォルダー・本文までの検索、メール一覧の CSV 出力ができます。

## まとめ

- Outlook がある: 「Outlook データ ファイルを開く」で読めるが、mbox / eml には書き出せない。
- Linux / WSL: `readpst -r -j 0 -o out file.pst`（mbox）または `-e`（eml）。`-j 0` は必須、削除済みアイテムも欲しければ `-D`。
- Windows だけで: `pip install libpff-python` と上のスクリプト。
- 使えなくなったアカウントの .ost: 同じツールで読める（Outlook には追加できない）。
