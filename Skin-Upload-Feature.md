## Skin Upload Feature

SVC includes a skin upload feature that allows clients to upload custom textures to the server for use in-world.

### Texture Directories

| Directory | Purpose |
|---|---|
| `config/svc/skins/` | Stores textures locally on the client. |
| `serverconfig/svc/skins/` | Stores textures on the server for loading and use in-world. |

### Slim Textures

Append `_slim` to a texture's filename to designate it as a slim (Alex) model.

Examples:
- `example.png` — Standard (Steve) model.
- `example_slim.png` — Slim (Alex) model.

### Uploading Skins

Upload a local skin texture to the server using:

`/svc uploadSkin <filename>`

### Upload Settings

The `UploadMode` setting controls who is allowed to upload skins to the server.

| Mode | Description |
|---|---|
| `ALL` | Allows everyone to upload skins. |
| `WHITELIST` | Only allows players on the upload whitelist. |
| `BLACKLIST` | Allows everyone except players on the upload blacklist. |
| `OPERATORS` | Only allows server operators to upload skins. |
| `NONE` | Disables skin uploads. |