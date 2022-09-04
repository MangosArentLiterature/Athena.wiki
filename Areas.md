Areas are defined under `areas.toml`. Refer to `config_sample/areas.toml` for a sample configuration. New areas can be added by adding a new `[[Area]]` section in the file, and adding the area's settings underneath.
## Area settings
* `name STRING REQUIRED`: The name of the area.
* `background STRING REQUIRED`: The area's default background. This must be a background defined in `backgrounds.toml`.
* `evidence_mode STRING REQUIRED`: The area's default evidence mod. Permitted values are `"any"`, `"cms"`, or `"mods"`.
* `allow_iniswap BOOL`: Whether iniswapping is allowed in the area.
* `allow_cms BOOL`: Whether users are allowed to become CMs in the area.
* `force_nointerrupt BOOL`: Whether non-interrupting preanims are forced in the area.
* `force_bglist BOOL`: Whether the server's background list is enforced in the area, only allowing backgrounds defined in `backgrounds.toml` to be set.
* `lock_bg BOOL`: Whether the server's background list is locked, preventing it from being changed.
* `lock_music BOOL`: Whether non-CMed users are prevented from playing music in the area.
