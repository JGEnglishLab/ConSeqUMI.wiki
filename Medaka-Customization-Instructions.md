The program offers [medaka](https://github.com/nanoporetech/medaka) as a consensus sequence method. Medaka has variables that can be adjusted according to the end users need. Because users of ConSeqUMI may want to adjust these medaka settings, we've made the specific settings editable by the end user.

The settings for medaka are specified as the `medakaCommandLine` variable in the `ConSeqUMI/src/ConSeqUMI/consensus/config.py` file. _**The program will use this line to determine medaka settings, so if end users edit this line the changes will be reflected by ConSeqUMI.**_ At present, these settings are the following:

```
medaka_consensus -f -m r941_min_high_g303
```

Note that the input, draft file and output parameters (`-i`, `-d` and `-o` flags) are provided by ConSeqUMI later. YOU SHOULD NOT ADD THESE to the `config.py` file.
