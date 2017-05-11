# Running the Pipeline

In one tab (as `luigid` blocks, and `luigid --background` is a pain to kill)

```bash
$ luigid
```

In a separate tab

```bash
$ cd example
$ orchard template link.yaml
```

Fill in the configuration file that was generated using the first infile as

'test_files/a.txt'

```bash
$ orchard build link.yaml config.yaml
```

Then launch the generated luigi python file using the following command:

```bash
$ orchard launch test.py
```
