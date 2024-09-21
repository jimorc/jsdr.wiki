# jsdr

This page is to be written. Information will be added as the jsdr program is developed.

## Command-Line

`jsdr` may be called from a terminal as follows: `jsdr [options]`

The following options are supported:

`--debug`: By default, the logging level is set to Info. Using this option, the logging level will be set to Debug. A logging level of Debug
outputs all logging messages.

`--error`: By default, the logging level is set to Info. Using this option, the logging level will be set to Error. With this logging level,
only error and fatal messages are logged.

`--help`: Prints a short usage message including information on the other options.

`--info`: This is the default logging level. This option is provided for completeness. With this logging level, fatal, error, and info
messages are logged.

`--out [fileName]` or `--out=[fileName]`: Changes the logging file from the default of `~/jsdr.log` to the specified fileName. If the fileName
is specified as "stdout", then log messages are output to Stdout.

### Logging Levels

jsdr has 4 logging levels:

* Fatal - logs messages about fatal program errors. `jsdr' is usually terminated after the logging of a fatal message.
* Error - logs messages about errors detected while the program executes. These messages may indicate a programming or hardware error.
Typically, the program can recover from these errors.
* Info - logs information messages.
* Debug - logs debugging information. Debug messages are used to trace program execution and in many cases the value of various settings.
This level may help to debug program errors, but it also logs a huge number of messages.

Setting the logging level to any of these values also causes messages for the levels above the specified logging level to also be logged. For 
example, setting the logging level to Info will result in the logging of all Fatal, Error, and Info messages.
