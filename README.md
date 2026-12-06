# deadpool grub theme (｡•̀ᴗ-)✧

a minimal grub2 theme made for debian with sharp corners and tinos font.

<img width="1896" height="986" alt="image" src="https://github.com/user-attachments/assets/1532fc5c-80ab-40bb-8304-422cecbc9022" />

## features (ﾉ◕ヮ◕)ﾉ*:･ﾟ✧

- sharp 0px corners
- dark glass boot menu
- red selection bar and thin timeout bar
- tinos font
- custom background image

## install on debian (•̀ᴗ•́)و

1. copy the theme folder to `/boot/grub/themes/`:
```bash
sudo cp -r deadpool /boot/grub/themes/
```

2. edit `/etc/default/grub` and set:
```ini
GRUB_TIMEOUT=5
GRUB_GFXMODE=1920x1080
GRUB_GFXPAYLOAD_LINUX=keep
GRUB_THEME="/boot/grub/themes/deadpool/theme.txt"
```

3. update grub:
```bash
sudo update-grub
```

## change the background (つ✧ω✧)つ

replace `/boot/grub/themes/deadpool/background.png` with any png image you like.

if your image is jpg or webp, convert it to a 1080p png with ffmpeg:
```bash
ffmpeg -y -i your_image.jpg -vf "scale=1920:1080:force_original_aspect_ratio=increase,crop=1920:1080" -frames:v 1 -update 1 /boot/grub/themes/deadpool/background.png
```

## note (｡･ω･｡)

if your screen uses another size, change `GRUB_GFXMODE` to match your monitor.
