# Starting, Stopping, and Reloading Configuration

`nginx -s signal`

Where `signal` may be one of the following:
* `stop` — fast shutdown
* `quit` — graceful shutdown
* `reload` — reloading the configuration file
* `reopen` — reopening the log files

Get list of running nginx processes: `ps -ax | grep nginx`