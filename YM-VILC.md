# Veil Iris Lights Compat (VILC)
> Minecraft 1.21.1 | NeoForge | Fabric | Client-side only

<div align="center">
  <img src="https://github.com/user-attachments/assets/c00a2c34-11aa-400b-9acc-040ef24a6a2d" width="5%" align="left">
</div>

<p align="center">
<br>
  <strong>VILC draws the Veil lights itself, with or without a shaderpack.</strong><br>
</p>

---

Any Problems? Take a look at our Q.A

## Features
* Colored lights with shaders: point, spot and area lights from Veil, with strong colors that mix properly (red + blue = magenta)
* Visible light beams in the air, for example from spotlights, with adjustable quality, reach and density
* Block shadows from lamps, up to 128 blocks around you
* Moving lights such as rotating spotlights or flashlights
* Lights of other mods look like they do in Veil itself
* TaCZ Expert: weapon lights stay real Veil lights with a shaderpack (can be turned off)
* F3 shows which mods your lights come from, handy when you want to know where a light belong

## Settings

> [!NOTE]
> With YM Colored Lights installed, both mods share one settings screen.

Open the settings from the mod list (or Mod Menu) or with `O`.

* **Quality**: presets Performance, Balanced and High, light-FPS boost or set the light limits and shadows yourself

<img width="30%" alt="grafik" src="https://github.com/user-attachments/assets/3fe8aadc-980c-4b39-951a-8638e859dae8" />

* **Light beams**: on/off, quality, reach (16 to 512 blocks or render distance) and density
<img width="30%" alt="grafik" src="https://github.com/user-attachments/assets/89896d84-4511-4f95-8b6b-55feadf814af" />

* **Light pass**: exposure, color strength and saturation, additive light  
<img width="30%" alt="grafik" src="https://github.com/user-attachments/assets/22f4b98d-cd70-48d4-a63b-6373dbcf68fd" />

* **Other**: DEBUG and light source labels for F3, TaCZ Expert option

## For Mod Developers
> Mods using Veil's standard point, spot and area lights work automatically. Extra beam shaping, occlusion tags and the settings bridge are described in the README of the source repository.

<html><body>
<!--StartFragment--><h2>Requirements</h2>

Dependency | Requirement
-- | --
[YM!] Duct Tape  | 0.3.0
Iris, Sodium and Veil | 4.5.2 or newer
NeoForge or Fabric | NeoForge 21.1.265+ / Fabric Loader 0.20.1+ with Fabric API
Minecraft | 1.21.1

# Download
Download on [Modrinth](https://modrinth.com/mod/veil-iris-lights-compat)

Download on [Curseforge](https://www.curseforge.com/minecraft/mc-mods/ym-veil-iris-lights-compat-vilc)

## Q.A

### Q:I have a lot of lights and sometimes some lights doesnt turn on! :(
A:You've reached your maximal point or area lights limit. Make sure you checked your VILC settings and cranked up that point and area lights!
