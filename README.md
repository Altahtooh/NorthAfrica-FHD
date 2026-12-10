# NorthAfrica-FHD

تصميم 1080p خفيف لأجهزة Enigma2.

## عربي

- قوائم بسيطة وسريعة.
- لوحة NorthAfrica-FHD Setup لتغيير الشكل واللون.
- اختصارات الصوتيات والترجمة وشفرات الفيد.
- مجرّب على Egami 11 (بايثون 3.13، armv7l) وعلى OpenPLi.
- يُتوقّع عمله على صور بايثون 3 الأخرى (مثل OpenATV وOpenBH وPure2 وOpenDroid) ومعماريات aarch64 وmipsel، لكنه غير مجرّب عليها بعد.

### أمر التثبيت

```sh
wget --no-check-certificate -O /tmp/pkg.tgz "https://raw.githubusercontent.com/Altahtooh/NorthAfrica-FHD/main/NorthAfrica-FHD.tar.gz" && tar -xzf /tmp/pkg.tgz -C / && rm -f /tmp/pkg.tgz && init 4 && sleep 2 && init 3
```

## English

- Simple 1080p menus for daily use.
- NorthAfrica-FHD Setup panel for layouts and colors.
- Quick access to audio, subtitles, and feed keys.
- Tested on Egami 11 (Python 3.13, armv7l) and OpenPLi.
- Expected to work on other Python 3 images (OpenATV, OpenBH, Pure2, OpenDroid) and aarch64/mipsel, not yet tested.

### Install command

```sh
wget --no-check-certificate -O /tmp/pkg.tgz "https://raw.githubusercontent.com/Altahtooh/NorthAfrica-FHD/main/NorthAfrica-FHD.tar.gz" && tar -xzf /tmp/pkg.tgz -C / && rm -f /tmp/pkg.tgz && init 4 && sleep 2 && init 3
```

ناصر بشير (Altahtooh) - صبراتة.
