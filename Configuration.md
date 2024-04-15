# Configuration

RNAnue can be configured, both, with a configuration file or through the command line, where the latter has precedence. The following table lists the available settings:

| Parameter | Default | Description |
| --------- | ------- | ----------- |
| readtype | SE | Read type which can be either single-end (=SE) or paired-end (=PE) |
| ctrls | - | Absolute path to directory containing the control samples (if available) with additional subdirectories for each library |
| trtms | - | Absolute path to directory containing the treatment samples with additional subdirectories for each library |
| outdir | - | Absolute path to directory to store the results of RNAnue | 
| threads | 1 | Number of threads to use |