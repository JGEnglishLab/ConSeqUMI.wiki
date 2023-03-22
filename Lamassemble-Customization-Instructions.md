The program offers [lamassemble](https://gitlab.com/mcfrith/lamassemble/) as a consensus sequence method. Lamassemble has variables that can be adjusted according to the end users need. Because users of ConSeqUMI may want to adjust these lamassemble settings, we've made the specific settings editable by the end user.

The settings for lamassemble are specified as the `lamassembleCommandLine` variable in the `ConSeqUMI/src/ConSeqUMI/consensus/config.py` file. At present, these settings are the following:

```
lamassemble [PATH TO LAST-TRAIN FILE] --end -g60 -m 40
```

Note that the input parameter is provided by ConSeqUMI later. YOU SHOULD NOT ADD THIS to the config.py file.
