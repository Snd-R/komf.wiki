You can run komf as a daemon server or as a cli tool for one-off operation

`java -jar komf.jar [OPTIONS]`

### options:

`--config-dir` - config directory that will be used for all external files including config file. Config file must be
named `application.yml`. This option overrides all other config path options

`--config-file` - path to config file

`--verbose` - flag to enable debug messages

`--media-server` - media server on which to execute subcommands. Available values are `komga` or `kavita`. Defaults to komga if not
provided. Ignored in server mode

### Commands

subcommands will launch komf without starting server or event listener and will perform specified operation. Example of
a command:

`java -jar komf.jar --config-file=./application.yml series update 09PQAG2PDNW4V`

### series search

`komf series search NAME` - searches series in komga by specified name

### series update

`komf series update ID` - launches metadata auto identification for provided series id

### series identify

`komf series identify ID` - manual identification that allows you to choose from the list of metadata provider search
results

### series reset

`komf series reset ID` - resets all metadata for provided series id

### library update

`komf library update ID` - launches metadata auto identification for provided library id

### library reset

`komf library reset ID` - resets all metadata for provided library id