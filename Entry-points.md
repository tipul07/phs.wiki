### PHS default entry points

Out of the box, PHS has 7 entry point scripts, each telling the framework how it should handle the request and how to respond.

- *index.php* This is the main entry point and (usually) it handles normal web requests and will (usually) respond with HTML pages
- *_ajax.php* As the name implies this entry point will handle all AJAX calls and response will be either a JSON or a HTML body depending on request parameters
- *_api.php* If framework is confugured to accept API calls (like GET api/XXXX), this entry point will handle them. If default API classes are used, response will be a JSON.
- *_bg.php* Some functionalities (usually the ones that take longer to execute) can be pushed in a background action using `PHS_bg_jobs::bg_run_job()` method call. Response of this entry point is logged in log files using `PHS_Logger::logf()`
- *_agent.php* As framework might need some actions to be executed once every X hours, this entry point will be added in a crontab file. Output of this entry point will be logged (using `PHS_Logger::logf()`) in agent.log file
- *_agent_bg.php* As `_agent.php` finds actions that should be triggered at current time, it will spawn `_agent_bg.php` scripts for each action that should be run in async mode.
- *_remote.php* PHS can "talk" with another (remote) PHS platform after they get connected. Once connected, PHS A can run actions from PHS B and response of the action can be used directly as an array. Response payload from B will be available in sync call to A as array. Only actions derived from `PHS_Remote_action` action class can be called by remote domains. You can control who can run actions in your PHS copy by allowing (or not) remote platforms to initiate incoming remote action calls.

### Custom entry points

You can always create your own entry point to do some custom work on the request or an action response by creating a file in framework root directory, lets say `custom_entry_point.php`. In order to bootstrap the framework and have its functionality available in entry point the only thing you have to do is `include( 'main.php' );` in the top of the file:

*custom_entry_point.php*

```php
include( 'main.php' );

// Special code to manage request parameters
use \phs\PHS;
PHS::execute_route();
// Special code to manage action result
```

You can check pre-defined entry points to understand how each prepares the request before handing it to the framework to be processed.

One thing to notice is that some entry points (the ones which will execute the action in background process) don't need sessions. In order to tell the framework no session is required before bootstrap starts you will have to define a constant (PHS_PREVENT_SESSION) like so: `define( 'PHS_PREVENT_SESSION', true );`
