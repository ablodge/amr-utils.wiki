# AMRs

Our class `AMR_Reader` supports a number of AMR formats to handle the variety of ways AMRs are stored. Any of the following formats can be loaded using the following code.
```
from amr_utils.amr_readers import AMR_Reader

reader = AMR_Reader()
amrs = reader.load(amr_file, remove_wiki=True)
```
You can also load AMRs from a directory of AMR files.
```
amrs = reader.load_from_dir(amr_dir, remove_wiki=True)
```

All AMR formats require AMRs to be separated by a blank line.
## Basic Input Format

Basic formats are best for using simple, hand-written AMRs. For example, if you wish to use our AMR Visualizer script on an example AMR, you can save data like the following to a text file. AMR strings may be on a single line `(c/chase-01 :ARG0 (d/dog) :ARG1 (c2/cat))` or on multiple lines.

Simple AMR strings with no metadata:
```
(c/chase-01 :ARG0 (d/dog)
	:ARG1 (c2/cat))
```

Simple AMR strings with sentence only:
```
# Dogs chase cats.
(c/chase-01 :ARG0 (d/dog)
	:ARG1 (c2/cat))
```

## Metadata Input Format
Most AMR datasets store AMRs with some metadata information using a `# ::metadata` tag for each metadata item.
Simple metadata:
```
# ::id 1
# ::tok Dogs chase cats .
(c/chase-01 :ARG0 (d/dog)
	:ARG1 (c2/cat))
```


JAMR-style graph metdata:
```
# ::id 1
# ::tok Dogs chase cats .
# ::node	c	chase-01
# ::node	d	dog
# ::node	c2	cat
# ::root	c	chase-01
# ::edge	chase-01	ARG0	dog	c	d
# ::edge	chase-01	ARG1	cat	c	c2
(c/chase-01 :ARG0 (d/dog)
	:ARG1 (c2/cat))
```
When reading AMRs with graph metadata, `AMR_Reader` infers node ids, edges, etc. from the graph metadata instead of the graph string. Above, in a given row, data is tab separated. The matadata entries include `# ::node    [node id]    [concept label]`, `# ::root    [node id]    [concept label]`, and `# ::edge    [source label]    [relation]    [target label]    [source id]    [target id]`. This JAMR format can also be extended with alignment token ranges, shown in the next section.


### Supported metadata types
The metadata fromat supports matadata tags of the form `# ::label ...` where `label` may be `id`, `snt`, `tok`, `alignmants`, `node`, `edge`, `root`, etc. If `label` is unrecognized it will be stored in the AMR object as `amr.metadata['label']`.  



# Alignments

Unfortunately, every major AMR aligner seems to come with its own data format. Our `AMR_Reader` can read alignments for LDC, JAMR, and ISI style formats and convert them to a normalized format for data consistency. Here is a summary of alignment formats supported. `AMR_Reader` automatically detects the alignment format and parses accordingly. You can load alignments from one of the formats in this section as follows:
```
from amr_utils.amr_readers import AMR_Reader

reader = AMR_Reader()
amrs, alignments = reader.load(amr_file, remove_wiki=True, output_alignments=True)
```

## LDC
LDC releases AMR alignments using a metadata tag of the form:
```
# ::alignments 0-1.1 1-1 1-1.1.r 1-1.2.r 2-1.2
```
## JAMR
JAMR uses two alignment formats. The first uses a metadata tag of the following form:
```
# ::alignments 0-1|0.0 1-2|0 2-3|0.1+0.1.0
```

Additionally, JAMR stores alignments in its graph metadata format:
```
# ::id 1
# ::tok Dogs chase cats .
# ::node	0	chase-01	1-2
# ::node	0.0	dog	0-1
# ::node	0.1	cat	2-3
# ::root	0	chase-01
# ::edge	chase-01	ARG0	dog	0	0.0
# ::edge	chase-01	ARG1	cat	0	0.1
```
Above, the final column indicates the token range of the alignment.

## ISI
ISI indicates alignments inline in the AMR graph string using the following format.
```
(c/chase-01~e.1 :ARG0~e.1 (d/dog~e.0) :ARG1~e.1 (c2/cat~e.2))
```
Above `~e.x` is an alignment to the xth token.

# Node Ids

Different AMR formats also use different conventions for the unique id for each node. The following formats are supported.
- JAMR: 0.n represents the nth child of the root, not counting reentrancies, with indices starting at 0
- LDC/ISI: 1.n represents the nth child of the root, with indices starting at 1
- Letters: a, b, c, ... represent nodes with a concept beginning with 'a', 'b', or 'c' respectively. Ids a2, b2, c2, ... are used when a letter id is already taken, and so on. Ids x1, x2, x3, ... are used for attributes and concepts not beginning with a letter.

By default, `AMR_Reader` uses the LDC/ISI style of node ids. Any alignments are automatically converted to this format for data consistency. If you wish to use a different format node ids, you can change the parameter `style` in `AMR_Reader`, which supports options 'jamr', 'isi', or 'letters'.

```
reader = AMR_Reader(style='letters')
```

