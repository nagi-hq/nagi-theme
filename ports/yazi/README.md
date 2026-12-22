# Nagi for yazi

A yazi flavor. Its code previews use the Nagi [bat](../bat/README.md) theme.

```sh
mkdir -p ~/.config/yazi/flavors/nagi.yazi
cp nagi.toml ~/.config/yazi/flavors/nagi.yazi/flavor.toml
cp ../bat/Nagi.tmTheme ~/.config/yazi/flavors/nagi.yazi/tmtheme.xml
```

**Nagi Asa** (朝, the light variant): `nagi-asa.toml` and `../bat/Nagi-Asa.tmTheme`, copied the same way into `nagi-asa.yazi`.

Then turn them on in `~/.config/yazi/theme.toml`. yazi picks one to match your terminal:

```toml
[flavor]
dark = "nagi"
light = "nagi-asa"
```

The `[git]` colors are for the [git plugin](https://github.com/yazi-rs/plugins/tree/main/git.yazi). Made for yazi 26.9.
