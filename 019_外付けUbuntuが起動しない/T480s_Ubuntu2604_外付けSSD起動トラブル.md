# 中古ThinkPad T480sで外付けUbuntu 26.04が起動しない——原因は「つながっていなかった」だけだった

中古で手に入れたThinkPad T480sで、外付けSSDに入れたUbuntu 26.04 LTSを使おうとしたら、F12のブートメニューで「Ubuntu」を選んでもEnterがまったく効かない。

結論から書くと、原因は**電源を入れたときに外付けSSDがBIOSから見えていなかった**、それだけでした。ただ、そこにたどり着くまでに内蔵SSDを疑ったり、EFIの中身を覗いたりと、ずいぶん回り道をしました。

整備の現場と同じで、「どこまでは正常か」を一つずつ確かめていくと、最後は単純な接触不良に行き着く。その切り分けの過程を、コマンドと写真つきで残しておきます。

---

## 環境

- 本体：Lenovo ThinkPad T480s（中古）
- 内蔵SSD：WD PC SN720 512GB（前の持ち主のWindowsが入ったまま）
- 外付けSSD：500GB、JMicronチップのUSBケース
- OS：Ubuntu 26.04.1 LTS Desktop
- インストールUSB作成：自宅のUbuntuデスクトップ機

---

## 24.04と26.04、どっちを入れるか

最初に迷ったのがバージョン選びです。どちらもLTS（長期サポート版）なので、サポート切れの心配は当分ありません。

- **24.04 LTS**：通常サポートは2029年4月まで
- **26.04 LTS**：通常サポートは2031年4月まで

判断の目安はシンプルで、**新しく入れるなら26.04、すでに24.04で安定して動いているなら急いで上げなくていい**です。

自宅のサーバーは24.04のまま据え置き、ノートのT480sには新規で26.04を入れることにしました。26.04は、coreutilsのRust実装（uutils）やsudo-rsが標準になり、デスクトップもWayland専用になっています。古いスクリプトやXorg前提のツールを使っている場合は、少し注意が必要です。

---

## インストールUSBを作る

自宅のUbuntu機で、ddコマンドを使って作りました。

### 1. USBメモリのデバイス名を確認する

```bash
lsblk
```

```
sda           8:0    0   1.8T  0 disk /backup
sdb           8:16   0   1.8T  0 disk
sdc           8:32   1   7.2G  0 disk
└─sdc1        8:33   1   7.2G  0 part
nvme0n1     259:0    0 465.8G  0 disk
```

見分けるポイントは2つです。

- `RM`（取り外し可能）の列が `1` になっている
- 容量が8GB品の実容量（7.2G）と合っている

今回のUSBメモリは `/dev/sdc` でした。書き込み先には、パーティション番号の付かない `/dev/sdc` を指定します。`sda` や `sdb` を指定すると、バックアップ用のHDDが消えます。ddはよく「Disk Destroyer」と呼ばれるくらいなので、ここは本当に慎重に確認します。

### 2. ISOが見つからない

さっそく書き込もうとしたら、エラーになりました。

```
dd: 'ubuntu-26.04-desktop-amd64.iso' を開けませんでした: そのようなファイルやディレクトリはありません
```

`find` で探してみると、出てきたのは昔の18.04とWindows 11のISOだけ。そもそも、まだダウンロードしていませんでした。

```bash
find ~ -name "*.iso" 2>/dev/null
```

ちなみに、日本語環境のUbuntuではダウンロードフォルダが `~/Downloads` ではなく `~/ダウンロード` になっていることが多いので、探すときは注意してください。

### 3. ダウンロードして、壊れていないか確認する

ポイントリリース（26.04.1など）が出ているとファイル名が変わるので、まず公式サーバーにある実際のファイル名を確認します。

```bash
cd ~/ダウンロード
curl -s https://releases.ubuntu.com/26.04/ | grep -o 'ubuntu-26.04[^"]*desktop-amd64.iso' | sort -u
wget https://releases.ubuntu.com/26.04/ubuntu-26.04.1-desktop-amd64.iso
```

ダウンロードしたら、ハッシュ値で確認します。

```bash
wget https://releases.ubuntu.com/26.04/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing
```

`OK` と出れば問題ありません。

### 4. 書き込む

```bash
sudo dd if=ubuntu-26.04.1-desktop-amd64.iso of=/dev/sdc bs=4M status=progress oflag=sync
```

Windowsで作る場合は、Rufusを使うのが手軽です（パーティション構成：GPT、ターゲット：UEFI）。

---

## インストール中に出たもの

### 「Broken Desktop File」

T480sのF12でUSBから起動すると、いきなりこれが出ました。

![alt text](02_encryption.jpg)

インストーラーのショートカットが開けなかったというエラーです。ライブ環境が立ち上がりきる前にアイコンを押すと出やすいようです。いったん閉じて少し待つか、ドックやアプリ一覧から「Install Ubuntu」を起動し直せば先に進めます。USBの作り直しは不要でした。

ちなみに、画面上部の時刻が9時間ずれていますが、これについては後で触れます。

### 暗号化はどれを選ぶか


3つの選択肢の使い分けがあり、次のとおりです。

- **暗号化しない**：自宅で使うPCや検証機なら、これが一般的。トラブル時の復旧もいちばん簡単
- **パスフレーズで暗号化**：ノートPCを外に持ち出すならおすすめ。紛失や盗難にあっても、中身を読まれない
- **ハードウェアベース（TPM）**：BIOSの設定変更やファームウェア更新のあとにリカバリーキーを求められることがあり、まだ扱いが難しい

今回は「暗号化しない」を選びました。この選択が、あとで原因を絞り込むときに効いてきます（TPMの問題を最初から除外できた）。

---

## 本題：F12で「Ubuntu」を選んでも起動しない

インストールが終わって、いざ起動。F12のブートメニューには、ちゃんと「Ubuntu」の項目があります。


ところが、「Ubuntu」を選んでEnterを何度押しても、まったく反応しません。

### 切り分け1：内蔵SSDの中身を見る

インストールUSBからライブ環境で起動して、ディスクの構成を確認しました。

```bash
lsblk -f
sudo efibootmgr -v
```


内蔵SSD（`nvme0n1`）の中身は、次のとおりでした。

- `nvme0n1p1`：FAT32のEFIパーティション（100MB）
- `nvme0n1p2`：Windowsの予約領域（MSR）
- `nvme0n1p3`：NTFS（Windows本体）
- `nvme0n1p4`：NTFS（Windowsの回復パーティション）

Ubuntuなら必ずあるはずの `ext4` のパーティションが、どこにもありません。

EFIパーティションの中も覗いてみました。

```bash
sudo mount /dev/nvme0n1p1 /mnt
ls /mnt/EFI /mnt/EFI/ubuntu /mnt/EFI/BOOT
```


`ubuntu` フォルダがなく、中身は `Boot` と `Microsoft` だけ。内蔵SSDは、前の持ち主のWindowsが入ったままの状態でした。

一方、`efibootmgr` で見ると、本体（NVRAM）に登録されている「Ubuntu」の項目は、次のディスクを指していました。

```
Boot0001* Ubuntu  HD(1,GPT,77e1b18f-0401-42ec-8702-ad030a16d7a1,0x800,0x219800)/\EFI\ubuntu\shimx64.efi
```

ID（PARTUUID）が `77e1b18f…` の、約1GBのEFIパーティション。内蔵SSDとは別物です。

### 切り分け2：外付けSSDが見えていない

ということは、Ubuntuが入っている外付けSSDのほうを確認すればいいはずです。ところが、`lsblk` に外付けSSDが出てきません。

```bash
lsblk -o NAME,SIZE,MODEL,TRAN
```

```
sda          0B SD/MMC                     usb   ← 本体のSDカードリーダー（空）
sdb        7.2G Storage Media              usb   ← インストールUSB
nvme0n1  476.9G WDC PC SN720 SDAQNTW-512G  nvme  ← 内蔵SSD（Windows）
```

`dmesg` にも、USB機器をつないだときに出るはずのログが一行もありません。OSから見て、**外付けSSDがつながったこと自体が検出されていない**状態でした。

そこで、ログを表示したまま外付けSSDを抜き挿ししてみます。

```bash
sudo dmesg -w
```

今度は認識されました。

```
usb 2-2: new SuperSpeed USB device number 4 using xhci_hcd
usb 2-2: Manufacturer: JMicron
scsi host2: uas
sd 2:0:0:0: [sdc] 976773168 512-byte logical blocks: (500 GB/466 GiB)
sdc: sdc1 sdc2
```

JMicronチップのUSBケースが、USB 3.0（SuperSpeed）・UAS接続で、`sdc` として認識されています。

### 切り分け3：PARTUUIDを照合する

最後に、外付けSSDのEFIパーティションのIDを確認しました。

```bash
lsblk -f /dev/sdc
sudo blkid /dev/sdc1
```

```
sdc1  vfat  FAT32
sdc2  ext4  1.0
/dev/sdc1: ... TYPE="vfat" PARTUUID="77e1b18f-0401-42ec-8702-ad030a16d7a1"
```

本体に登録されていた「Ubuntu」の項目と、**PARTUUIDがぴったり一致**しました。


つまり、

- 起動エントリは、最初から外付けSSDを正しく指していた
- EFIパーティションも、Ubuntu本体（ext4）も無事だった
- **電源を入れたときに、外付けSSDがBIOSから見えていなかった**

ということです。指す先が存在しないので、Enterを押しても無反応だった、というオチでした。

インストールUSBを抜き、外付けSSDをしっかり挿してから電源を入れ、F12で「Ubuntu」を選ぶと、あっさり起動しました。

### 再発防止

- 外付けSSDは、電源を入れる**前に**しっかり挿しておく（BIOSは起動時につながっているディスクしか見ない）
- 同じ症状が出たら、まず抜き挿しするか、別のポートで試す
- 再発するようなら、ケーブルを交換する（USBケースの付属ケーブルは弱いことが多い）
- いつも外付けから起動するなら、BIOSの Startup → Boot で「Ubuntu」をいちばん上にしておく

内蔵SSDがWindowsのままだったことは、結果的に今回の不具合とは無関係でした。目立つ異常に気を取られて、そっちを疑ってしまった。エンジンの不調で、たまたま見つけたオイル漏れを犯人だと思い込むようなものです。

![alt text](03_boot_menu.jpg)

---

## おまけ1：時刻が9時間ずれる理由

ライブ環境の時計が、9時間ちょうどずれていました。

原因は、**本体の時計（RTC）が日本時間で記録されていた**ことです。

- 時計はディスクではなく、T480sのマザーボードにある
- 前の持ち主が使っていたWindowsは、RTCを**ローカル時間（日本時間）**で記録する
- Ubuntuは、RTCを**UTC**として読む

そのため、どのディスクから起動しても9時間ずれます。9時間「ちょうど」なので、ボタン電池切れなどの故障ではないと判断できます。

```bash
sudo timedatectl set-timezone Asia/Tokyo
sudo timedatectl set-ntp true
```

NTPで時刻が合わせ直されると、`dmesg` に次の1行が出ていました。

```
systemd-journald[1141]: Time jumped backwards, rotating.
```

見立てどおり、本体の時計が9時間進んでいたので、それを戻したというログです。

WindowsとUbuntuを両方使う（デュアルブート）場合は、Ubuntu側をWindowsに合わせます。

```bash
sudo timedatectl set-local-rtc 1
```

---

## おまけ2：初期セットアップ

### アプリのインストール

```bash
sudo apt update && sudo apt upgrade -y

# Chrome（公式.deb。以後はaptで自動更新される）
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install ./google-chrome-stable_current_amd64.deb

# VS Code
sudo snap install code --classic

# Dropbox
sudo apt install nautilus-dropbox
dropbox start -i
```

ClaudeとEvernoteには、Linux向けの公式デスクトップアプリがありません。Chromeでそれぞれのサイトを開き、メニューの「ページをアプリとしてインストール」で、独立したウィンドウのアプリとして使っています。

### GitHubにSSHで接続する

```bash
ssh-keygen -t ed25519 -C "GitHubのメールアドレス"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

公開鍵をGitHubに登録するときに、2回つまずきました。

**1回目：** `We got an error adding your GPG key.`
→ 「New SSH key」ではなく、すぐ下の「**New GPG key**」に貼り付けていました。同じページに並んでいるので間違えやすいです。

**2回目：** `Key is invalid. You must supply a key in OpenSSH public key format`
→ ターミナルから範囲選択でコピーしたときに、改行や余計な文字が混ざっていました。クリップボードに直接入れると確実です。

```bash
sudo apt install wl-clipboard
wl-copy < ~/.ssh/id_ed25519.pub
```

貼り付けるのは、`ssh-ed25519 AAAA…` で始まる**1行だけ**です。`.pub` の付いていない秘密鍵は、絶対に貼り付けないでください。

```bash
ssh -T git@github.com
# Hi ユーザー名! You've successfully authenticated... と出れば成功
```

### 無変換キーで英数、変換キーでひらがな

Macのように、無変換キーで英数（直接入力）、変換キーでひらがなに切り替えられるようにしました。Mozcのプロパティ → 一般 → キー設定の「編集」で、次の行を追加します。

- 直接入力／Henkan → IMEを有効化
- 入力前／Henkan → ひらがなに入力切替
- 入力前／Muhenkan → IMEを無効化
- 変換前入力中／Muhenkan → IMEを無効化
- 変換中／Muhenkan → IMEを無効化
- 変換前入力中／Henkan → ひらがなに入力切替

もともとあるMuhenkanやHenkanの行は、先に削除しておきます。設定したら、`ibus restart` で反映されます。

---

## まとめ

今回の切り分けを振り返ると、こうなります。

1. 起動エントリは何を指しているか（`efibootmgr -v`）
2. 指している先のディスクは存在するか（`lsblk`、`dmesg`）
3. IDは一致するか（`blkid` のPARTUUID）

上から順に確認していけば、「設定は正しい、モノがつながっていない」という結論にたどり着けます。

症状だけを見て「設定が壊れた」「入れ直そう」と決めつける前に、どこまでが正常かを一つずつ確かめる。クルマの整備でも、PCの修理でも、やることは同じでした。
