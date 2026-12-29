# Celadon Air · 雨过天青

[中文介绍与安装](README.zh-CN.md) · [Download the full skin for free](Celadon-Air-1.0.0.zip?raw=true) · [Illustrated guide](Setup-Guide.pdf)

I wanted a green Pinyin bar with rounded corners. Somewhere along the way I ended up with a lake.

![The sun sets and the moon rises over a small lake beside the Fcitx 5 candidate row](Air-Timelapse.webp)

*That’s a whole day in 12 seconds. On your desktop the sky follows the clock.*

The first time I put the mountains inside the bar, the peaks barely cleared the words. I took the border off, let the hills stick up a little, and left a few ripples hanging below. That became **Floating**.

I kept **Framed** too. If you like everything tucked into one tidy row, it looks like this.

![The same landscape inside the rounded candidate bar](Framed-Timelapse.gif)

## Try it

The ZIP includes all six light and dark skins, the animation helper, its Python source and an uninstaller. You can [watch the short film](Celadon-Air-Showcase.mp4?raw=true) before installing anything.

I tested animation on **Ubuntu 24.04, GNOME on X11 and Fcitx 5 Classic UI**. You’ll need a working input method such as Pinyin. The [guide](Setup-Guide.pdf) covers missing packages and first-time setup. On Wayland, try the still themes. Apps that draw their own word list may ignore the skin.

Extract the whole ZIP. In the folder containing `install.sh`, open Terminal and run this as your regular user.

```sh
bash install.sh --check
```

If it says **Ready to install**, run the installer.

```sh
bash install.sh
```

Full setup changes the Classic UI appearance and starts a small local drawing app at login. It only draws while the word list is open. It doesn’t read keystrokes or send anything to a server.

Press Super and search for **Celadon**. My pick is **Floating, Auto, Slow**. For a quick look, choose Dusk and type `qingci` in Pinyin. Pause before you hit Space and watch the light under the sun.

## Still themes only

Skip both commands above and run `bash install.sh --themes-only`. In **Fcitx 5 Configuration → Addons → Classic User Interface**, pick your light and dark themes. I’d try Mist and Moon first.

## Going back

Keep the extracted folder. Close Celadon’s settings and leave Fcitx running. If you chose themes only, first switch both themes away from Celadon. From the original folder, run `bash uninstall.sh`.

[File checksums](SHA256SUMS.txt) · [简体中文](README.zh-CN.md)
