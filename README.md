# Minecraft Stack Calculator · StackPort

**Turn a Minecraft material list into stacks, spare items and storage slots.**

[Download ZIP](https://github.com/vbqu/minecraft-stack-calculator/archive/refs/heads/main.zip) · by [vbqu](https://github.com/vbqu) · [MIT](LICENSE)

![StackPort with the built-in example](preview.png)

## Start here

Extract the entire ZIP and open **index.html** in a recent Chromium browser. The example is editable. Reset restores the demo and discards current edits.

Use one item per line. The default stack size is 64. Enter a third value for items that stack differently.

Matching names are combined before rounding the extra allowance up to a whole item. Each partially filled stack occupies one slot. Containers are assumed empty and can mix materials. The preview shows the first 50 materials. The CSV includes all entries. Item names and stack limits are supplied by you, so custom servers work too.

Use **Download** to save `materials.csv`. The example and your edits stay on your device.

## Optional Windows setup

Run **Install.cmd** after extracting. This copies the app into `%LOCALAPPDATA%\Programs\StackPort` and adds **StackPort.cmd** to the Start menu. Remove that folder and the launcher under `%APPDATA%\Microsoft\Windows\Start Menu\Programs` to uninstall. The installer has not been tested on Windows.

## Development

Edit **index.html** directly. No build step, network requests or accounts. Project code is [MIT](LICENSE).

Run the offline Chromium checks with Python 3.10+.

```sh
python -m pip install playwright pillow
python -m playwright install chromium
python test.py
```

Set `SCREENSHOT=1` to regenerate the README preview or `CHROMIUM` to select an installed executable.
