---
title: Fritzbox
---

## 6490 debranden

Quelle: <https://www.ip-phone-forum.de/threads/fritzbox-6490-v7-debranding-branding-entfernen.316480/#post-2532416>

Vorgehen, um eine 6490 mit KDG-Branding von 7.01 zu debranden und auf das aktuelle Image (hier 7.57) zu bringen:

- ncftp herunterladen und installieren (<http://www.ncftp.com/ncftp/>)
- aktuelles Image von avm.de laden (hier `FRITZ.Box_6490_Cable-07.57.image`), nach `C:\` kopieren und mit 7-Zip entpacken
- die Dateien aus `FRITZ.Box_6490_Cable-07.57\var\remote\var\tmp` nach `C:\` kopieren und umbenennen in `arm.filesystem.image` und `arm.kernel.image`
- die Dateien aus `FRITZ.Box_6490_Cable-07.57\var\remote\var\tmp\x86` nach `C:\` kopieren und umbenennen in `x86.filesystem.image` und `x86.kernel.image`
- cmd öffnen, Box vom Strom trennen, an den PC anschließen und wieder an den Strom

```shell
ncftp -u adam2 -p adam2 192.168.178.1
quote MEDIA FLSH        # -> Media set to MEDIA_FLASH
binary
passive                 # -> passive on
put -z arm.filesystem.image mtd11
put -z arm.kernel.image mtd12
put -z x86.filesystem.image mtd13
put -z x86.kernel.image mtd14
quote GETENV linux_fs_start
# 0 ausgegeben  -> quote SETENV linux_fs_start 1
# 1 ausgegeben  -> quote SETENV linux_fs_start 0
quote SETENV firmware_version avm
bye
```

- Box vom Strom trennen, kurz warten, wieder anschließen → fertig

## Config decodieren

```shell
git clone https://gitlab.com/xiretza/fritzdecode.git
cd fritzdecode
cargo +nightly run --release decrypt ../FRITZ.Box_6490_Cable_141.07.57_29.11.25_1028.export >../FRITZ.Box_6490_Cable_141.07.57_29.11.25_1028.export.plaintext
```