The program uses [starcode](https://github.com/gui11aume/starcode) to cluster UMI sequences. Starcode has variables that can be adjusted according to the end users need. Because users of ConSeqUMI may want to adjust these starcode settings, we've made the specific settings editable by the end user.

The settings for starcode are specified as the `starcodeCommandLine` variable in the `ConSeqUMI/src/ConSeqUMI/config.py` file. _**The program will use this line to determine starcode settings, so if end users edit this line the changes will be reflected by ConSeqUMI.**_ At present, these settings are the following:

```
starcode --seq-id -q
```

Note that the input and output parameters (`-i` and `-o` flags) are provided by ConSeqUMI later. YOU SHOULD NOT ADD THESE to the `config.py` file.