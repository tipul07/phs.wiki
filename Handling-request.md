### Booting up

As described in [Entry points](https://github.com/tipul07/phs/wiki/Entry-points) page, a request to PHS framework will first hit an entry point script which will start framework bootstrap process by including `main.php` file. This file defines all required constants and variables which represents configuration of our application (TODO link to configuration details). Important to note is `PHS_PATH` constant which we will refer in this page which says framework root directory as absolute server path.

Note: If you don't see a `main.php` in framework root directory (`PHS_PATH`), you dhoulf make sure PHS installation is correctly done (TODO link to installation page).

After configuration section, `main.php` will include `bootstrap.php` file which will start bootstrap flow.

Bootstrap flow means:
- define common functions (by including `PHS_PATH.system/functions.php`)
- include all framework class files
- setup languages system
- setup logging system
- setup database with MySQLi as default driver
- setup crypting system
- initialize session (if required)
- bootstrap all active plugins (TODO add link to plugin structure page)

After all bootstrap process is finished, entry point script will tell system to execute an action based on route requested in request (TODO add link to routing page). This is done by calling `PHS::execute_route()`.

### Execute action



