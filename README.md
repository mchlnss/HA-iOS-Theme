# iOS Themes

[![Action Status](https://github.com/mchlnss/HA-iOS-Theme/workflows/yamllint/badge.svg)](https://github.com/mchlnss/HA-iOS-Theme/actions)
[![hacs_badge](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://hacs.xyz/docs/faq/custom_repositories/)
[![homeassistant_community](https://img.shields.io/badge/HA%20community-forum-brightgreen)](https://community.home-assistant.io/t/ios-dark-and-light-mode-with-easy-background-change/206215)
[![Github Stars](https://img.shields.io/github/stars/mchlnss/HA-iOS-Theme)](https://github.com/mchlnss/HA-iOS-Theme)

> **This is a fork** of [basnijholt/lovelace-ios-themes](https://github.com/basnijholt/lovelace-ios-themes) that aligns the design with Apple's Human Interface Guidelines (see [Apple design](#️-apple-design-human-interface-guidelines)). It is not affiliated with the original project and is **not** the `iOS Themes` entry of the HACS store; install it as a custom repository (see [Installation](#installation)).
>
> The iOS Theme by @basnijholt and modified from @kalkih's [Gist](https://gist.github.com/kalkih/fbe84b371ef7f992c3bd51b235e2c299). Licensed under the MIT license of the original project, see [LICENSE](LICENSE).

A generalized version of [*iOS Dark Mode Theme*](https://github.com/basnijholt/lovelace-ios-dark-mode-theme)!
This includes both **Dark and Light Mode** and 7 different HomeKit backgrounds.
Installing this theme adds 42 different themes:
- `ios-light-mode-dark-green`
- `ios-dark-mode-dark-green`
- `ios-light-mode-light-blue`
- `ios-dark-mode-light-blue`
- `ios-light-mode-light-green`
- `ios-dark-mode-light-green`
- `ios-light-mode-orange`
- `ios-dark-mode-orange`
- `ios-light-mode-blue-red`
- `ios-dark-mode-blue-red`
- `ios-light-mode-red`
- `ios-dark-mode-red`
- `ios-light-mode-dark-blue`
- `ios-dark-mode-dark-blue`
- `...` and versions with the `-alternative` and `-lite` suffix

---

## **🍎 Apple design (Human Interface Guidelines)**

The themes follow Apple's Human Interface Guidelines as far as a Home Assistant theme (which can only set CSS variables) allows:

- **Colors:** exact UIKit dynamic system colors (`systemOrange`, `systemBlue`, `systemGreen`, `systemYellow`) and the label hierarchy `label` / `secondaryLabel` / `tertiaryLabel` for primary, secondary and disabled text.
- **Typography:** SF Pro (via `-apple-system`) on iPhone, iPad and Mac, semibold headings, no tracked capitals. Other platforms keep Roboto, because SF Pro may not be redistributed.
- **Material:** cards and dialogs are translucent glass (`backdrop-filter: blur() saturate()`) with a light hairline edge, 22 px corner radius. No `card-mod` needed.
- **Controls:** `UISwitch`-style colors (green track, white knob, translucent gray off-state) and `systemBlue` sliders.
- **State colors:** active lights and switches are `systemYellow`; use the `-alternative` variants for neutral icons.

What a theme **cannot** do: change the shape or size of controls (e.g. pill-shaped tile sliders), add press animations or restructure cards. Those need `card-mod` or dashboard configuration.

### Optional: card-mod (stage 2)

If [card-mod](https://github.com/thomasloven/lovelace-card-mod) is installed, the themes additionally apply (no per-card configuration needed):

- **Tile cards:** active tiles become light surfaces with dark text, tile feature sliders and buttons are 44 px pills, tiles shrink slightly while pressed.
- **Button cards:** the same press feedback.
- **Entities cards:** large bold title and an inset grouped list (no gaps, hairline separators).
- **All cards:** spring transitions, `corner-shape: squircle` in browsers that support it. Everything is switched off under "reduce motion".

Without card-mod nothing breaks, these entries are simply ignored. The rules rely on the card DOM of Home Assistant 2026.1 (`ha-card.active`, `hui-card-features`, `#states`) and may need a touch-up after larger frontend changes.

### Dashboard template (stage 3)

[`examples/dashboard.yaml`](examples/dashboard.yaml) is a ready-to-paste dashboard in the style of the Apple Home app: sections view, large heading cards with sensor badges, tile cards with brightness, position and temperature sliders, scene tiles and a grouped list for modes. Replace the placeholder entity IDs with your own. It uses only built-in cards; card-mod adds the finishing touches described above.

### Variants

| Suffix | Background | Material | Use for |
| --- | --- | --- | --- |
| *(none)* | remote (jsDelivr) | glass (blur) | phones, tablets, desktops |
| `-alternative` | local `/local/ios-themes/` | glass (blur), neutral active icons | offline setups |
| `-lite` | remote (jsDelivr) | **no blur**, more opaque cards | weak displays such as a Raspberry Pi kiosk or old tablets |

The blur is the only part that costs rendering performance, and only on the device that *displays* the dashboard; the Home Assistant server itself is not affected. On a weak display, pick a `-lite` theme.

---

## **🖼️ Backgrounds: Remote vs Local**

As of version **3.0.0** of the original project, it introduced an alternative to Base64-encoded background images to boost performance.

By default, iOS Themes now use **remote background images** hosted on GitHub for faster caching and loading times. However, for users that prefer to host images locally on their Home Assistant setup (or in environments with poor internet connectivity), `-alternative` versions of the themes are available, which use locally hosted background images.

### **Remote Backgrounds (Default)**

- The default themes use background images stored in our GitHub repository.
- To switch to the default themes, no configuration beyond the installation steps is necessary.

### **Local Backgrounds (Alternative Versions)**

For the alternative themes, you will need to **download the images and store them locally** in your Home Assistant's `/config/www/ios-themes` directory. Home Assistant automatically serves files from the `www` folder under `/local/`.

---

<details>
<summary>📥 How to Download Backgrounds for Local Use (Alternative Themes)</summary>

### **Step-by-Step Local Background Setup**:

To use locally hosted background images, follow the instructions below.

1. **Create the necessary directory**:
   Open a terminal (or SSH into your Home Assistant setup) and run the following command to ensure the correct folder structure is in place:
   ```bash
   mkdir -p /config/www/ios-themes
   ```

2. **Download the background images**:
   Download the required background images using `wget` commands. This will store them in the `/config/www/ios-themes` folder.
   
   For example:
   ```bash
   # Dark Blue background
   wget -O /config/www/ios-themes/homekit-bg-dark-blue.jpg https://raw.githubusercontent.com/basnijholt/lovelace-ios-themes/master/themes/homekit-bg-dark-blue.jpg
   
   # Light Blue background
   wget -O /config/www/ios-themes/homekit-bg-dark-blue.jpg https://raw.githubusercontent.com/basnijholt/lovelace-ios-themes/master/themes/homekit-bg-light-blue.jpg
   
   # Add more backgrounds as needed for other themes
   ```

   Repeat the command for all the backgrounds you need (ensure to replace `dark-blue.jpg` with the appropriate background name from the themes you're using).

3. **Switch to the alternative theme**:
   In your Home Assistant profile settings, select the **alternative version** of the theme you want to use.  
   Example: `ios-dark-mode-dark-blue-alternative`

   **Important:** For images hosted locally, the background paths in the theme are referenced as `/local/ios-themes/...`.

---

### **Command Summary for Downloading Backgrounds**:

Here are commands to download all available backgrounds:

```bash
# Dark Blue
wget -O /config/www/ios-themes/homekit-bg-dark-blue.jpg https://raw.githubusercontent.com/basnijholt/lovelace-ios-themes/master/themes/homekit-bg-dark-blue.jpg

# Light Blue
wget -O /config/www/ios-themes/homekit-bg-light-blue.jpg https://raw.githubusercontent.com/basnijholt/lovelace-ios-themes/master/themes/homekit-bg-light-blue.jpg

# Dark Green
wget -O /config/www/ios-themes/homekit-bg-dark-green.jpg https://raw.githubusercontent.com/basnijholt/lovelace-ios-themes/master/themes/homekit-bg-dark-green.jpg

# Light Green
wget -O /config/www/ios-themes/homekit-bg-light-green.jpg https://raw.githubusercontent.com/basnijholt/lovelace-ios-themes/master/themes/homekit-bg-light-green.jpg

# Orange
wget -O /config/www/ios-themes/homekit-bg-orange.jpg https://raw.githubusercontent.com/basnijholt/lovelace-ios-themes/master/themes/homekit-bg-orange.jpg

# Blue Red
wget -O /config/www/ios-themes/homekit-bg-blue-red.jpg https://raw.githubusercontent.com/basnijholt/lovelace-ios-themes/master/themes/homekit-bg-blue-red.jpg

# Red
wget -O /config/www/ios-themes/homekit-bg-red.jpg https://raw.githubusercontent.com/basnijholt/lovelace-ios-themes/master/themes/homekit-bg-red.jpg
```

---

After placing the images in the `/config/www/ios-themes/` directory, reload your Home Assistant theme settings (or restart Home Assistant) and enjoy using the responsive, locally hosted backgrounds!

</details>

---

## Screenshots

Screenshots of the original project (they show the **previous design**, before the Apple HIG changes) from [the original author's](https://github.com/basnijholt) Home-Assistant instance, [see the config files here :octocat:](https://github.com/basnijholt/home-assistant-config/).

Low quality `gif`, click [here](https://github.com/basnijholt/lovelace-ios-themes/raw/media/screenshots/overview.mp4) to see a `mp4` (or scroll down).

[![Theme - Overview](https://github.com/basnijholt/lovelace-ios-themes/raw/media/screenshots/overview.gif)](https://github.com/basnijholt/lovelace-ios-themes/raw/media/screenshots/overview.mp4)

### Overview

![Theme - Overview](https://github.com/basnijholt/lovelace-ios-themes/raw/media/screenshots/blue-red-dark.png)
![Theme - Overview](https://github.com/basnijholt/lovelace-ios-themes/raw/media/screenshots/blue-red-light.png)
![Theme - Overview](https://github.com/basnijholt/lovelace-ios-themes/raw/media/screenshots/dark-blue-dark.png)
![Theme - Overview](https://github.com/basnijholt/lovelace-ios-themes/raw/media/screenshots/dark-blue-light.png)
![Theme - Overview](https://github.com/basnijholt/lovelace-ios-themes/raw/media/screenshots/dark-green-dark.png)
![Theme - Overview](https://github.com/basnijholt/lovelace-ios-themes/raw/media/screenshots/dark-green-light.png)
![Theme - Overview](https://github.com/basnijholt/lovelace-ios-themes/raw/media/screenshots/light-blue-dark.png)
![Theme - Overview](https://github.com/basnijholt/lovelace-ios-themes/raw/media/screenshots/light-blue-light.png)
![Theme - Overview](https://github.com/basnijholt/lovelace-ios-themes/raw/media/screenshots/light-green-dark.png)
![Theme - Overview](https://github.com/basnijholt/lovelace-ios-themes/raw/media/screenshots/light-green-light.png)
![Theme - Overview](https://github.com/basnijholt/lovelace-ios-themes/raw/media/screenshots/orange-dark.png)
![Theme - Overview](https://github.com/basnijholt/lovelace-ios-themes/raw/media/screenshots/orange-light.png)
![Theme - Overview](https://github.com/basnijholt/lovelace-ios-themes/raw/media/screenshots/red-dark.png)
![Theme - Overview](https://github.com/basnijholt/lovelace-ios-themes/raw/media/screenshots/red-light.png)


## Installation

1. Installation of the themes with HACS.

* (If you do not have it yet) Install [HACS](https://hacs.xyz/docs/installation/manual).
* Open HACS, click the three dots at the top right and choose **Custom repositories**.
* Enter `https://github.com/mchlnss/HA-iOS-Theme` as repository and choose the category **Theme**.
* Search for and install `iOS Themes - Dark Mode and Light Mode`.
* Optional, for the extra effects of stage 2: install [card-mod](https://github.com/thomasloven/lovelace-card-mod) from the HACS category **Frontend**.

   Note: searching for `iOS Themes` in the HACS store installs the original project, not this fork.

2. Add the following code to your `configuration.yaml` file (reboot required).

```yaml
frontend:
  ... # your configuration.
  themes: !include_dir_merge_named themes
  ... # your configuration.
```

3. Add the following line to your `lovelace-ui.yaml` or use the RAW editor:
```yaml
background: var(--background-image)
```

So the end result will be something like [this example](https://github.com/basnijholt/home-assistant-config/blob/master/lovelace-ui.yaml).

## Automations to easily switch
**WARNING: if you want to switch themes using automations, you need to go to your profile and select "Backend-selected" for Theme!**

It is recommended to use [these automations (`basnijholt/home-assistant-config/automations/frontend.yaml`)](https://github.com/basnijholt/home-assistant-config/blob/master/automations/frontend.yaml) in combination with these:
```yaml
input_select:
  theme:
    options:
      - blue-red
      - dark-blue
      - dark-green
      - light-blue
      - light-green
      - orange
      - red
    icon: mdi:format-color-fill
  
input_boolean:
  dark_mode:
    name: Dark mode
    icon: mdi:theme-light-dark
  theme_alternative:
    name: Theme alternative (disable active state color)
```
Then add `input_select.theme`, `input_boolean.theme_alternative`, and `input_boolean.dark_mode` to your Lovelace UI.


## How does the code work

All the **42(!)** themes in [`themes/`](themes/) are **automatically generated** using [`create-themes.py`](create-themes.py) and the information in [`settings-light-dark.yaml`](settings-light-dark.yaml) is passed into [`template.jinja2`](template.jinja2).
The resulting file is [`themes/ios-themes.yaml`](themes/ios-themes.yaml) which contains all variants (different backgrounds and dark/light mode).
