### `height`

Default: `128`.

'Fixed' height to be considered when packing. Could be given either as exact Number of pixels, or String with relative size (like `"50%"`). Relative size will be calculated according to container (virtual group or `<juicy-tile-list>` itself) size, preferably also 'fixed'.

### `heightAuto`

Default: `false`.

Set to `true` to pre-calculate [fixed `height`](#height) before packing.
It reads tile's `.scrollHeight` after setting `.style.height` to `""`.


### `width`

Default: `256`.

'Fixed' width to be considered when packing. See [`height`](#height) for details

### `widthAuto`

Default: `false`.

See [`heightAuto`](#heightAuto) for details