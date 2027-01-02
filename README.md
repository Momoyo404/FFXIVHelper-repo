# FFXIV Helper

Dalamud repository URL (keep this address for future updates):

```text
https://raw.githubusercontent.com/Momoyo404/FFXIVHelper-repo/main/repo.json
```

## Installation

1. Open `/xlsettings` > Experimental > Custom Plugin Repositories. Add the URL above, enable it, and save.
2. Open `/xlplugins`, find **FFXIV Helper**, and install it.
3. Use `/ffh` to open settings. You can also use `/xldev` to show or hide the menu, then click **FFH** to toggle the settings window.

For automatic updates including third-party repositories, select **Automatically update all plugins** in your own Dalamud settings. Otherwise check/install updates through `/xlplugins`.

If you previously installed through the repository URL under the old GitHub username, keep that repository entry for now. The old address currently remains compatible; changing the only repository entry does not migrate Dalamud's recorded installation source. Existing users do not need to reinstall or delete their configuration.

Requires Dalamud API 15. Tested client version: `2026.11.25.0000.0000`. Other client versions require compatibility verification.
If you previously loaded a development copy, disable that copy and remove its Dev Plugin Location before installing through this repository. The developer can keep using the development copy separately for testing.

## Releases

Each version has an immutable `latest.zip` asset in its own GitHub Release. The repository index is updated only after the public asset passes checksum verification. User configuration and logs are not included.
