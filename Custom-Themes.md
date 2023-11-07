Since version 0.4.0, Supersonic supports user-defined custom themes! To add custom themes, a `<themename>.toml` file must be created in the themes subdirectory of Supersonic's config directory. The path depends on the OS:

* Linux: `~/.config/supersonic/themes`
* Windows: `C:\Users\<yourname>\AppData\Roaming\supersonic\themes`
* Mac OS: `~/Library/Application\ Support/supersonic/themes`

You can refer to the [default theme file](https://github.com/dweymouth/supersonic/blob/main/res/themes/default.toml) as an example.

The header (`[SupersonicTheme]` section) is mandatory. `Name` and `Version` are mandatory. `Version` is the version **of the theme file syntax**, currently 0.2. Additionally, one or both of `SupportsDark` and `SupportsLight` must be true. For dark, and light, respectively, colors are defined in the `[DarkColors]` and `[LightColors]` sections. Either `#RRGGBB` or `#RRGGBBAA` color syntax is supported, but note that a semi-transparent window is not supported (i.e. the window background will always have full opacity). Not every color must be defined - if a color is not defined in the theme file, the default value for that color for the dark or light built-in theme will be used. The full list of colors can be found by referring to the theme file parser [here](https://github.com/dweymouth/supersonic/blob/main/ui/theme/themefile.go#L32). For the most part, the color names are self-explanatory but you can also refer to the Fyne UI library's theme code [here](https://github.com/fyne-io/fyne/blob/master/theme/theme.go#L49) which has a comment for each color name describing how it is used in the UI.

Once theme files are placed in the directory, they will show up on the next launch of Supersonic, in the Settings dialog. Tweaking a theme in real time is not supported, but changes to a theme file can be re-applied without quitting the app by switching to a different theme and then back to the theme you're editing.

## Theme file syntax 0.2

Version 0.7.0 of Supersonic introduced the theme file syntax **0.2** which supports two new color names - **Hyperlink**, and **PageHeader**. With version 0.1 theme files, hyperlinks will continue to be drawn with the Primary color.

## Community-supplied themes

Feel free to edit this page to share your custom themes here!