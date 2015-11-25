## updWallp.sh
This is the main script and comes with 2 modes
* local-mode
* remote-mode

### Local-Mode
Local-mode will pick a random picture from a local user supplied folder

> ./updWallp.sh -l /path/to/a/local/image/folder

### Remote-Mode
The remote-mode needs internet access to download an art-picture from the Muzei project

> ./updWallp.sh -r


## updWallpShowOrg.sh
This script is a small helper which allows you to toggle back to the original version of the current wallpaper.
The time can be configured in config.sh

Simply call it like this:

> ./updWallpShowOrg.sh