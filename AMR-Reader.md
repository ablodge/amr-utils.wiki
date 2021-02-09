`AMR_Reader` supports loading AMRs from a variety of different formats


```
from amr_utils.amr_readers import AMR_Reader

reader = AMR_Reader()
amrs = reader.load(amr_file, remove_wiki=True)
```

```
reader = AMR_Reader()
amrs, alignments = reader.load(amr_file, remove_wiki=True, output_alignments=True)
```


```
reader = AMR_Reader()
amrs, alignments = reader.load_from_dir(amr_dir, remove_wiki=True, output_alignments=True)
```


`AMR_Reader` takes parameters
- `style`


The main usages supported are
- `reader.load(amr_file, remove_wiki=False, output_alignments=False)`
- `reader.load_from_dir(amr_dir, remove_wiki=False, output_alignments=False)`
- `reader.load_alignments_from_json(align_file)`
` `reader.save_alignments_to_json(align_file, alignments)`
- `reader.write_to_file(output_file, amrs)`