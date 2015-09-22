The first argument must be a path to a [configuration file](Configuration-File-Options).
All other arguments are optional but some can be used to overwrite some of the configuration file options.

###required:
    config_file           path to the configuration file

###optional arguments:  
    -h, --help            show this help message and exit  
    -v, --version         show program's version number and exit  
    -verbose, --verbose   display more information  
    -debug, --debug_mode  more information,
                          also temporary data will not be deleted  
    -log LOGFILE, --logfile LOGFILE  
                          output will also be written to this log file  

###optional config arguments:  
    -seed SEED            seed for random number generators  
    -s {0,1,2}, --phase {0,1,2}  
                          available options: 0,1,2
                          0 -> Full run,  
                          1 -> Only Comunity creation,  
                          2 -> Only Readsimulator  
    -id DATA_SET_ID, --data_set_id DATA_SET_ID  
                          id of the dataset,
                          part of prefix of read/contig sequence ids  
    -p MAX_PROCESSORS, --max_processors MAX_PROCESSORS  
                          maximum number of processors available  
