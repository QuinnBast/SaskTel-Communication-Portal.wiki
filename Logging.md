# Logging

When a flask server begins, it has the capability to log messages to the console as well as log messages to a log file. Configuring the built-in Flask logging system is extremely complex to configure the smallest change, however, this guide should provide an example of how to make changes to the logging system if needed. If more information is needed, view the [Flask logging documentation](http://flask.pocoo.org/docs/1.0/logging/).

## Setting the logging file
Flask logging is done through a Yaml configuration file. [This configuration file](https://github.com/QuinnBast/SaskTel-Communication-Portal/blob/master/REST/logs/logging.conf) handles logging for not only log files, but also logging to the console as well as log formats. In order to change the default log file, you will need to find the `handlers.file.filename` Yaml configuration. Changing the filepath in this location will change what file is used as the log file.

## Adding custom log/console output
In order to add custom debugging messages to the application's console or logs, you will need to import the respective messaging module. <br/>
To send messages to the console, `from REST.server import logconsole` to import the console messenger. <br/>
To send messages to the log file, `from REST.server import logfile` to import the log messenger. <br/><br/>

In order to send a message to the module, use the functions outlined below, where 'module' is the imported module indicated above.<br/><br/>

**module.DEBUG("Your Message Here")** -- sends your message with DEBUG priority level.<br/>
**module.INFO("Your Message Here")** -- sends your message with INFO priority level.<br/>
**module.WARNING("Your Message Here")** -- sends your message with WARNING priority level.<br/>
**module.ERROR("Your Message Here")** -- sends your message with ERROR priority level.<br/>
**module.CRITICAL("Your Message Here")** -- sends your message with CRITICAL priority level.<br/><br/>

**NOTE:** If the Flask server has been configured to not output console or logging information, then the information will not be logged as no messenger is configured to send messages. Ensure that before sending a message, you check if the configuration is enabled. To check if a configuration is enabled, import the configuration module `from REST.server import config`. <br/><br/>

To check if logging is enabled: `if config.logging: # output to file here`
To check if console output is enabled: `if config.verbose: # output to console here`
