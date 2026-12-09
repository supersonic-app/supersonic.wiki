Since version 0.4.0, Supersonic supports user-defined custom themes! To add custom themes, a `<themename>.toml` file must be created in the themes subdirectory of Supersonic's config directory. The path depends on the OS:

* Linux: `~/.config/supersonic/themes`
* Linux (Flatpak): `~/.var/app/io.github.dweymouth.supersonic/config/supersonic/themes`
* Windows: `C:\Users\<yourname>\AppData\Roaming\supersonic\themes`
* Mac OS: `~/Library/Application\ Support/supersonic/themes`

You can refer to the [default theme file](https://github.com/dweymouth/supersonic/blob/main/res/themes/default.toml) as an example.

The header (`[SupersonicTheme]` section) is mandatory. `Name` and `Version` are mandatory. `Version` is the version **of the theme file syntax**, currently 0.2. Additionally, one or both of `SupportsDark` and `SupportsLight` must be true. For dark, and light, respectively, colors are defined in the `[DarkColors]` and `[LightColors]` sections. Either `#RRGGBB` or `#RRGGBBAA` color syntax is supported, but note that a semi-transparent window is not supported (i.e. the window background will always have full opacity). Not every color must be defined - if a color is not defined in the theme file, the default value for that color for the dark or light built-in theme will be used. The full list of colors can be found by referring to the theme file parser [here](https://github.com/dweymouth/supersonic/blob/main/ui/theme/themefile.go#L32). For the most part, the color names are self-explanatory but you can also refer to the Fyne UI library's theme code [here](https://github.com/fyne-io/fyne/blob/master/theme/theme.go#L49) which has a comment for each color name describing how it is used in the UI.

Once theme files are placed in the directory, they will show up on the next launch of Supersonic, in the Settings dialog. Tweaking a theme in real time is not supported, but changes to a theme file can be re-applied without quitting the app by switching to a different theme and then back to the theme you're editing.

## Theme file syntax 0.2

Version 0.7.0 of Supersonic introduced the theme file syntax **0.2** which supports two new color names - **Hyperlink**, and **PageHeader**. With version 0.1 theme files, hyperlinks will continue to be drawn with the Primary color.

## Community-supplied themes

Feel free to edit this page to share your custom themes here!

#### Breeze theme by [SnipeX_](https://github.com/SnipeXandrej)
<details>
  <summary>breeze.toml</summary>

  ```toml
[SupersonicTheme]
Name = "Breeze"
Version = "0.1"
SupportsDark = true
SupportsLight = true

[DarkColors]
PageBackground = "#1A1D1F"
ListHeader = "#31363B"
PageHeader = "#292D32"
Background = "#31363B"
ScrollBar = "#316D8E"
Button = "#31363B"
InputBackground = "#31363B"

[LightColors]
PageBackground = "#FFFFFF"
ListHeader = "#DDE0E2"
PageHeader = "#EFF0F1"
Background = "#DDE0E2"
ScrollBar = "#316D8E"
Button = "#DDE0E2"
InputBackground = "#DDE0E2"
  ```
</details>

Breeze Dark                |  Breeze Light
:-------------------------:|:-------------------------:
![Breeze_dark](https://github.com/dweymouth/supersonic/assets/11980981/6223553e-0942-436b-9497-b33eddd044af)  |  ![Breeze_light](https://github.com/dweymouth/supersonic/assets/11980981/e0f6108f-e8b5-49bf-bf43-041927b01c97)

#### Flexoki theme by [foldfree](https://github.com/foldfree)
<details>
  <summary>flexoki.toml</summary>

  ```toml
[SupersonicTheme]
Name = "Flexoki"
Version = "0.2"
SupportsDark = true
SupportsLight = true

[DarkColors]
PageBackground = "#100F0F"
InputBackground = "#343331"
InputBorder = "#575653"
MenuBackground = "#343331"
OverlayBackground = "#343331"
Pressed = "#5E409D"
Hyperlink = "#CECDC3"
ListHeader = "#282726"
PageHeader = "#343331"
Background = "#1C1B1A"
ScrollBar = "#403E3C"
Button = "#403E3C"
DisabledButton = "#1C1B1A"
Separator = "#403E3C"
Foreground = "#CECDC3"

[LightColors]
PageBackground = "#FFFCF0"
InputBackground = "#E6E4D9"
InputBorder = "#B7B5AC"
MenuBackground = "#FFFCF0"
OverlayBackground = "#FFFCF0"
Pressed = "#8B7EC8"
Hyperlink = "#100F0F"
ListHeader = "#E6E4D9"
PageHeader = "#DAD8CE"
Background = "#F2F0E5"
ScrollBar = "#CECDC3"
Button = "#E6E4D9"
DisabledButton = "#F2F0E5"
Separator = "#CECDC3"
Foreground = "#100F0F"
```
</details>

Flexoki Dark                |  Flexoki Light
:-------------------------:|:-------------------------:
<img src="https://github.com/dweymouth/supersonic/assets/5303666/882be436-b2fb-43f1-81be-8da5a35354e3"/>  |  <img src="https://github.com/dweymouth/supersonic/assets/5303666/4229798e-47c1-4074-81cd-1b474876b2e8"/>

#### Nord theme by [GavinL2001](https://github.com/GavinL2001)
<details>
   <summary>nord.toml</summary>

  ```toml
[SupersonicTheme]
Name = "Nord"
Version = "0.2"
SupportsDark = true
SupportsLight = true

[DarkColors]
PageBackground = "#2E3440"
ListHeader = "#3B4252"
PageHeader = "#3B4252"
Background = "#3B4252"
ScrollBar = "#4C566A"
Button = "#434C5E32"
InputBackground = "#434C5E32"
Hyperlink = "#81A1C1"
Pressed = "#5E81AC"
Foreground = "#E5E9F0"

[LightColors]
PageBackground = "#E5E9F0"
ListHeader = "#D8DEE9"
PageHeader = "#D8DEE9"
Background = "#D8DEE9"
ScrollBar = "#D8DEE9"
Button = "#ECEFF4F0"
DisabledButton = "#D8DEE9F0"
Foreground = "#3B4252"
Hyperlink = "#4C566A"
Pressed = "#5E81AC"
  ```
</details>

Nord Dark                |  Nord Light
:-------------------------:|:-------------------------:  
![Nord Dark](https://github.com/dweymouth/supersonic/assets/51942756/200bc460-cc18-4795-8211-3e128d19165b) | ![Nord Light](https://github.com/dweymouth/supersonic/assets/51942756/45d43eba-b94a-45a5-b0a7-bccaa14b6841)


#### Aqua theme by [Masterlocker](https://github.com/masterlocker)
<details>
  <summary>aqua.toml</summary>

  ```toml
[SupersonicTheme]
Name = "Aqua"
Version = "0.2"
SupportsDark = true
SupportsLight = true

[DarkColors]
PageBackground = "#0f3c3e"
InputBackground = "#3b658d"
InputBorder = "#56a1a9"
MenuBackground = "#000000"
OverlayBackground = "#000000"
Pressed = "#5E409D"
Hyperlink = "#0f9361"
ListHeader = "#00838a"
PageHeader = "#00494d"
Background = "#104c4f"
ScrollBar = "#F3F3F3"
Button = "#16415f"
DisabledButton = "#1C1B1A"
Separator = "#403E3C"
Foreground = "#00e5ff"

[LightColors]

PageBackground = "#0990ae"
InputBackground = "#3b658d"
InputBorder = "#56a1a9"
MenuBackground = "#3ca9d3"
OverlayBackground = "#3ca9d3"
Pressed = "#6a47b4"
Hyperlink = "#1241db"
ListHeader = "#03a5ae"
PageHeader = "#09a3bf"
Background = "#0989c1"
ScrollBar = "#F3F3F3"
Button = "#0162b9"
DisabledButton = "#06426e"
Separator = "#615e5a"
Foreground = "#ffffff"
```
</details>

Aqua Dark                |  Aqua Light
:-------------------------:|:-------------------------:
![Aqua Dark](https://github.com/user-attachments/assets/7600775b-6487-403b-9c06-d02bc2a47fd5)|![Aqua Light](https://github.com/user-attachments/assets/c8b6fd7f-cc7e-44fb-af26-c576f596d1cc)


#### Adwaita theme by [Tuba2](https://github.com/Tuba2)
<details>
  <summary>Adwaita.toml</summary>

  ```toml
[SupersonicTheme]
Name = "Adwaita"
Version = "0.2"
SupportsDark = true
SupportsLight = true

[DarkColors]
PageBackground = "#1E1E1E"
Foreground = "#FFFFFF"
InputBackground = "#454545"
InputBorder = "#00000000"
MenuBackground = "#383838"
OverlayBackground = "#383838"
Pressed = "#666666"
Hyperlink = "#A5A5A5"
ListHeader = "#242424"
PageHeader = "#242424"
Background = "#303030"
ScrollBar = "#636363"
Button = "#303030"
DisabledButton = "#242424"
Disabled = "#6E6E6E"
Error = "#C01C28"
Focus = "#4C4C4C"
Placeholder = "#A5A5A5"
Primary = "#78AEED"
Hover = "#3E3E3E"
Separator = "#00000000"
Shadow = "0000005c"
Success = "26A269"
Warning = "#CD9309"

[LightColors]
PageBackground = "#FAFAFA"
Foreground = "#000000cc"
InputBackground = "#F0F0F0"
InputBorder = "#00000000"
MenuBackground = "#FAFAFA"
OverlayBackground = "#FAFAFA"
Pressed = "#DCDCDC"
# Hyperlink value was originally #919191, but contrast was poor.
# Thus I instead borrowed the foreground text color value from Libadwaita.
Hyperlink = "#000000cc"
ListHeader = "#FAFAFA"
PageHeader = "#FAFAFA"
Background = "#FFFFFF"
ScrollBar = "#D5D5D5"
Button = "#FFFFFF"
DisabledButton = "#FAFAFA"
Disabled = "#C2C2C2"
Error = "#E01B24"
Focus = "#D8D8D8"
Placeholder = "#919191"
Primary = "#1C71D8"
# Hover value was originally #F1F1F1, but contrast was poor.
# Thus I instead borrowed the search bar background color value from Tab View in Adwaita Demo.
Hover = "#E6E6E6"
Separator = "#00000000"
Shadow = "0000001f"
Success = "2EC27E"
Warning = "#E5A50A"
```
</details>

Adwaita Dark                |  Adwaita Light
:-------------------------:|:-------------------------:
![Adwaita_dark](https://github.com/user-attachments/assets/17689507-9209-459a-9808-5fb321641841)|![Adwaita_light](https://github.com/user-attachments/assets/353f26d2-2196-4ca6-ad4d-6973309ca8c0)


#### Sway theme by [laristein007](https://github.com/laristein007)
<details>
  <summary>sway.toml</summary>

  ```toml
[SupersonicTheme]
Name = "Sway"
Version = "0.2"
SupportsDark = true
SupportsLight = true

[DarkColors]
#PageBackground = "#100F0F"
PageBackground = "#000000"
InputBackground = "#181818"
InputBorder = "#575653"
MenuBackground = "#181818"
OverlayBackground = "#141414"
Pressed = "#181818"
Hyperlink = "#00bfff"
ListHeader = "#000000"
PageHeader = "#181818"
Background = "#121212"
ScrollBar = "#403E3C"
Button = "#222222"
DisabledButton = "#141414"
Separator = "#403E3C"
Foreground = '#f9f9f9'

[LightColors]
PageBackground = "#ffffff"
InputBackground = "#e5e5e5"
InputBorder = "#dde0e2"
MenuBackground = "#cccccc"
OverlayBackground = "#ffffff"
Pressed = "#999999"
Hyperlink = "#1e90ff" #Album, artist name, etc
ListHeader = "#ffffff"
PageHeader = "#ffffff"
Background = "#ffffff"
ScrollBar = "#999999"
Button = "#e5e5e5"
DisabledButton = "#999999"
Separator = "#e5e5e5"
Foreground = '#191919' #Text, and UI elements
  ```
</details>

Sway Dark                |  Sway Light
:-------------------------:|:-------------------------:
![sway-dark](https://github.com/user-attachments/assets/753706bb-c121-4bc3-b1f3-05c8a8b183de)|![sway-light](https://github.com/user-attachments/assets/d38d68a1-39e0-401d-a036-4d797f45e571)


#### AMOLED theme by [qizzle](https://github.com/qizzle)
<details>
  <summary>amoled.toml</summary>

  ```toml
[SupersonicTheme]
Name = "AMOLED"
Version = "0.2"
SupportsDark = true
SupportsLight = false

[DarkColors]
PageBackground = "#000000"
InputBackground = "#000000"
InputBorder = "#FFFFFF1A"
MenuBackground = "#000000"
OverlayBackground = "#000000"
Pressed = "#FFFFFF1A"
Hyperlink = "#ffffff"
ListHeader = "#ffffff0D"
PageHeader = "#000000"
Background = "#000000"
ScrollBar = "#FFFFFF1A"
Button = "#000000"
DisabledButton = "#000000"
Separator = "#FFFFFF1A"
Foreground = "#FFFFFF"
Hover = "#1A1A1A"
  ```
</details>

AMOLED Dark
:-------------------------:
![amoled-dark](https://github.com/user-attachments/assets/e7551233-57e1-4422-8011-6b351c9bc7c6)


#### [Catppuccin](https://github.com/catppuccin/supersonic) for Supersonic
🎧 Soothing pastel theme for Supersonic

Catppuccin
:-------------------------:
![catpuccin-supersonic](https://github.com/catppuccin/supersonic/blob/main/assets/preview.webp)

#### base16 Ashes
[base16 Ashes](https://emacsthemes.com/themes/base16-ashes) ported to Supersonic by [michaelScopic](https://github.com/michaelScopic)

<details>
  <summary>base16-Ashes.toml</summary>

  ```toml
[SupersonicTheme]
Name          = "Base16 Ashes"
Version       = "0.2"
SupportsDark  = true
SupportsLight = false

[DarkColors]
ListHeader        = "#393f45"
PageBackground    = "#1c2023"
PageHeader        = "#1c2023"
Background        = "#1c2023"
Button            = "#393f45"
DisabledButton    = "#747c84"
Disabled          = "#c7ccd1"
Error             = "#C01C28"
Focus             = "#959faa"
Foreground        = "#f3f4f5"
Hyperlink         = "#95aec7"
InputBackground   = "#1c2023"
InputBorder       = "#ae95c7"
MenuBackground    = "#1c2023"
OverlayBackground = "#393f45"
Placeholder       = "#393f45"
Pressed           = "#c0dfff"
Primary           = "#ae95c7"
ScrollBar         = "#393f45"
Selection         = "#393f45AA"
Separator         = "#ae95c7"
Warning           = "#ffffc0"
  ```
  Font used in pictures: [UbuntuMono Nerd Font](https://nerdfonts.com/font-downloads)
</details>

Home page                  | Album view                | Now Playing
:-------------------------:|:-------------------------:|:-------------------------:
![base16-Ashes Home page](https://github.com/user-attachments/assets/3365b775-8e3c-4bd4-9e46-5416cec6701f)|![base16-Ashes Album view](https://github.com/user-attachments/assets/7d60a949-7d50-46f6-9cf3-d3337370c23c)|![base16-Ashes Now Playing](https://github.com/user-attachments/assets/32c92fe4-794a-4f0c-a0dd-e418586e5f6f)

### More Orange

Added a bit of orange flavor. Only supports dark theme.

<details>
<summary>moreorange.toml</summary>

```toml
[SupersonicTheme]
Name = "More Orange"
Version = "0.2"
SupportsDark = true
SupportsLight = false

[DarkColors]
ListHeader        = "#393f45"
PageBackground    = "#1c2023"
PageHeader        = "#1c2023"
Background        = "#1c2023"
Button            = "#393f45"
DisabledButton    = "#747c84"
Disabled          = "#c7ccd1"
Error             = "#C01C28"
Focus             = "#959faa"
Foreground        = "#f3f4f5"
Hyperlink         = "#FF8C00"
InputBackground   = "#1c2023"
InputBorder       = "#FF8C00"
MenuBackground    = "#1c2023"
OverlayBackground = "#393f45"
Placeholder       = "#393f45"
Pressed           = "#c0dfff"
Primary           = "#FF8C00"
ScrollBar         = "#393f45"
Selection         = "#393f45AA"
Separator         = "#FF8C00"
Warning           = "#ffffc0"
```
</details>

#### [Matugen](https://github.com/InioX/matugen) template for Supersonic
<details>
<summary> config.toml extract for Matugen </summary>

```toml
[templates.supersonic]
input_path = "templates/adaptative-supersonic.toml"
output_path = "~/.dotfiles/supersonic/themes/adaptative-supersonic.toml"
post_hook = "killall supersonic-desktop && supersonic-desktop --start-minimized &"
```

This post_hook is the only way I found to reload the theme :(
</details>

<details>
<summary>supersonic-matugen.toml</summary>

```toml
[SupersonicTheme]
Name = "Matugen integration for Supersonic"
Version = "0.2"
SupportsDark = true
SupportsLight = false

[DarkColors]
PageBackground = "{{ colors.background.default.hex }}"
ListHeader = "{{ colors.surface_container.default.hex }}"
PageHeader = "{{ colors.surface_container.default.hex }}"
Background = "{{ colors.surface_container.default.hex }}"
Button = "{{ colors.surface_variant.default.hex }}"
DisabledButton = "{{ colors.surface_container_high.default.hex }}"
Disabled = "{{ colors.on_surface_variant.default.hex }}"
Error = "{{ colors.error.default.hex }}"
Focus = "{{ colors.surface_container_highest.default.hex }}"
Foreground = "{{ colors.on_background.default.hex }}"
ForegroundOnError = "{{ colors.on_error.default.hex }}"
ForegroundOnPrimary = "#303446FF"
ForegroundOnSuccess = "#303446FF"
ForegroundOnWarning = "#303446FF"
HeaderBackground = "{{ colors.outline.default.hex }}"
Hover = "{{ colors.on_primary.default.hex }}"
Hyperlink = "{{ colors.on_surface.default.hex }}"
InputBackground = "{{ colors.surface_container_low.default.hex }}"
InputBorder = "{{ colors.surface_container.default.hex }}"
MenuBackground = "{{ colors.surface_container.default.hex }}"
OverlayBackground = "{{ colors.surface_container.default.hex }}"
Placeholder = "{{ colors.on_surface_variant.default.hex }}"
Pressed = "#41455966"
Primary = "{{ colors.primary.default.hex }}"
ScrollBar = "#292C3C99"
Selection = "{{ colors.primary_container.default.hex }}"
Separator = "#232634FF"
Success = "#A6D189FF"
Warning = "#E5C890FF"
```
</details>

Matugen for Supersonic
:-------------------------:
![matugen-supersonic](https://github.com/user-attachments/assets/d647b7d6-cc89-4643-ac4b-8a0f238c788f)




#### [Windows 98](https://github.com/bbrks/supersonic-theme-win98) for Supersonic
:window: Windows 98 theme for Supersonic

Windows 98 (Light)
:-------------------------:
![supersonic-theme-win98](https://github.com/bbrks/supersonic-theme-win98/blob/main/screenshot.png?raw=true)




#### Spotify Dark theme by [jameslashmar](https://github.com/jameslashmar)
Black window chrome, #121212 panels, white text and Spotify's green (#1ED760) accent. Dark only.
<details>
  <summary>spotify-dark.toml</summary>

  ```toml
# Spotify-style dark theme for Supersonic (theme syntax 0.2). Colours only: Supersonic themes
# cannot change fonts, corner radius or sizes, and the page header is one flat colour (Spotify
# tints it from the album cover; Supersonic can't).
# Palette: black window chrome, #121212 panels, #1F1F1F / #282828 raised surfaces, white text,
# #B3B3B3 secondary text, green #1ED760 accent.

[SupersonicTheme]
Name = "Spotify Dark"
Version = "0.2"
SupportsDark = true
SupportsLight = false

[DarkColors]
Background = "#000000"         # window chrome around the panels, player bar
PageBackground = "#121212"     # the main panels
PageHeader = "#1F1F1F"         # block behind album, artist and playlist headers
ListHeader = "#181818"         # the "# Title Time" row of track lists
Foreground = "#FFFFFF"
Placeholder = "#B3B3B3"
Disabled = "#FFFFFF4D"
Primary = "#1ED760"            # play button, sliders, highlights
Hyperlink = "#FFFFFF"
Button = "#1F1F1F"
DisabledButton = "#1A1A1A"
Hover = "#FFFFFF1A"
Pressed = "#FFFFFF26"
Selection = "#FFFFFF33"
Focus = "#1ED76080"
InputBackground = "#1F1F1F"
InputBorder = "#FFFFFF1A"
MenuBackground = "#282828"
OverlayBackground = "#282828"
ScrollBar = "#FFFFFF4D"
Separator = "#FFFFFF1A"
Shadow = "#00000099"
Error = "#F15E6C"
Warning = "#FFA42B"
Success = "#1ED760"
  ```
</details>

Spotify Dark
:-------------------------:
![spotify-dark](https://github.com/user-attachments/assets/bffaa2d8-9047-4d29-a9fb-fcac63874d62)

