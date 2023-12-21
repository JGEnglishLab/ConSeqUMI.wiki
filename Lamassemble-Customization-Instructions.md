The program offers [lamassemble](https://gitlab.com/mcfrith/lamassemble/) as a consensus sequence method. Lamassemble has variables that can be adjusted according to the end users need. Because users of ConSeqUMI may want to adjust these lamassemble settings, we've made the specific settings editable by the end user.

The settings for lamassemble are specified as the `lamassembleCommandLine` variable in the `ConSeqUMI/src/ConSeqUMI/consensus/config.py` file. _**The program will use this line to determine lamassemble settings, so if end users edit this line the changes will be reflected by ConSeqUMI.**_ At present, these settings are the following:

```
lamassemble mat_path_filled_in_programmatically --end -g60 -m 40
```

Note that the input parameter is provided by ConSeqUMI later. YOU SHOULD NOT ADD THIS to the config.py file.
