[TBC]
===

Concept
===

The receiver has several configuration parameters that can be defined previous to execution. Those parameters can be 
specified within code in a Python dictionary or in a separate JSON File and served as an input parameter to the 
receiver. The receiver will load default values for the configuration parameters not specified.

Parameters
===

Those configuration parameters are:

* `scenario_path`: Path to the scenario data file.
* `exec_path`: Path to the folder where the receiver will search for the Merkle Tree root, Public Key and KROOT files, and where will store the keys and the logs (if no log path is specified).
* `merkle_name`: Name of the Merkle Tree root file. Shall be in the GSA XML format.
* `pubkey_name`: Name of the stored Public Key file. Shall be in the GSA XML format.
* `kroot_name`: Name of the stored KROOT file. Shall have one line with the DSM KROOT complete message in hexadecimal and another line with the NMA Header in hexadecimal.
* `file_log_level`: Log level for the file logs. Possible values are: `debug`, `info`, `warning`, `error`, and `critical`. Default set to `info`.
* `console_log_level`: Log level for the console logs. Possible values are: `debug`, `info`, `warning`, `error`, and `critical`. Default set to `debug`.
* `log_console`: Boolean value indicating if the receiver should log to console. Default set to `True`.
* `logs_path`: Path to the folder where the logs will be saved. It defaults to the same folder as the {exec\_path`.
* `sync_source`: Source used to perform the synchronization check. Possible values are: 0 (subframe time), 1 (user defined time), 2 (NTP), 3 (RTC). Default set to 0.
* `sync_time`: If the synchronization source is set to user defined, this will be the UTC time used.
* `tl`: Loose time synchronization requirement for a secure TESLA protocol initialization. Default to 30 seconds.
* `b`: Maximum error of time reference at the beginning of the 1st bit of information from the file. Default to [TBD].
* `ns`: Number of satellites in the Galileo constellation. Default to 36 satellites. 
* `tag_length`: Number of bits from verified tags to accumulate to consider the corespondent data authenticated. Default set to 80 bits.