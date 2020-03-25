# PHS Entry points

Out of the box, PHS has 6 entry point scripts, each telling the framework how it should handle the request and how to respond.

- *index.php* This is the main entry point and (usually) it handles normal web requests and will (usually) respond with HTML pages
- *_ajax.php* As the name implies this entry point will handle all AJAX calls and response will be either a JSON or a HTML body depending on request parameters
- *_api.php* If framework is confugured to accept API calls (like GET api/XXXX), this entry point will handle them. If default API classes are used, response will be a JSON.
- *_bg.php* Some functionalities (usually the ones that take longer to execute) can be pushed in a background action using PHS_bg_jobs::bg_run_job() method call. Response of this entry point is logged in log files using PHS_Logger::logf()
- *_agent.php* As framework might need some actions to be executed once every X hours, this entry point will be added in a crontab file. Output of this entry point will be logged (using PHS_Logger::logf()) in agent.log file
- *_agent_bg.php* As _agent.php finds actions that should be triggered at current time, it will spawn _agent_bg.php scripts for each action that should be run in async mode.
