# Dancy — Move a dance mod to an emote you already have

If a dance mod replaces an emote you haven’t unlocked in FFXIV, use Dancy to bind its animation to one you already have. You can also give two dances separate triggers when they use the same emote.

## Rebind a dance in Penumbra

1. With the mod installed in Penumbra, open `/dancy`, select the mod and choose **Scan mod for emote overrides**.
2. Select the source option containing the dance. Choose an emote your character can use and click **Create Dancy override**.
3. Select the new Dancy option in Penumbra, enable the mod for your character and try the target emote in game.

Dancy writes a separate option using copies of the animation files. You can switch back in Penumbra. To change the music that plays with the dance, see [Soundy](https://github.com/lnjanos/yueImport).

## Install Dancy in Dalamud

1. Open Dalamud settings with `/xlsettings` and select **Experimental**.
2. Add the URL below under **Custom Plugin Repositories** and save.
3. Open the plugin installer with `/xlplugins`, search for **Dancy** and select **Install**.

```text
https://raw.githubusercontent.com/lnjanos/peepingtim/master/SamplePlugin/yuck.json
```
