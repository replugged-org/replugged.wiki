### Locations

Plugins and themes are stored in the `plugins/` and `themes/` folders respectively. These folders can be found at the following paths, depending on your operating system:

- Windows: `%APPDATA%/replugged`
- macOS: `~/Library/Application Support/replugged`
- Other: `$XDG_CONFIG_HOME/replugged` or `~/.config/replugged`

These folders are automatically created the first time you run Replugged.

### Installing

Using our [plugin template](https://github.com/replugged-org/plugin-template), running the build command will automatically install the plugin into the correct folder. In the future, Replugged will have a plugin/theme manager to make the process easier.

For now, plugins and themes are available as .asar files in #plugin-links and #theme-links on our Discord server. To install a plugin or theme:

1. Download its .asar file.
2. Drag the file into the appropriate folder (`plugins` or `themes`).
3. Restart Discord.

### Uninstalling

To uninstall a plugin or theme:

1. Delete its folder or .asar file from `plugins/` or `themes/`.
2. Restart Discord.