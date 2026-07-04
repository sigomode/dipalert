# Cover images

Rendered PNGs (2× retina) are in this folder; editable HTML sources in `src/`.

To change text/colors, edit the HTML and re-render:

```bash
cd src
CH=/opt/pw-browsers/chromium   # or: chromium / google-chrome
$CH --headless --no-sandbox --hide-scrollbars --force-device-scale-factor=2 \
    --window-size=1280,720 --screenshot=../cover-main-1280x720.png "file://$PWD/cover-main.html"
$CH --headless --no-sandbox --hide-scrollbars --force-device-scale-factor=2 \
    --window-size=600,600 --screenshot=../thumbnail-600x600.png "file://$PWD/thumbnail.html"
$CH --headless --no-sandbox --hide-scrollbars --force-device-scale-factor=2 \
    --window-size=1280,720 --screenshot=../gallery-whats-inside-1280x720.png "file://$PWD/gallery-whats-inside.html"
$CH --headless --no-sandbox --hide-scrollbars --force-device-scale-factor=2 \
    --window-size=1280,720 --screenshot=../gallery-specs-1280x720.png "file://$PWD/gallery-specs.html"
```

Gumroad sizes: covers 16:9 (1280×720), thumbnail 1:1 (600×600 minimum).
