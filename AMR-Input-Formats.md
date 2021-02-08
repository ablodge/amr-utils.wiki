Our library supports many AMR formats 

```
(c/chase-01 :ARG0 (d/dog)
	:ARG1 (c2/cat))
```


```
# Dogs chase cats.
(c/chase-01 :ARG0 (d/dog)
	:ARG1 (c2/cat))
```

```
# ::id 1
# ::tok Dogs chase cats .
(c/chase-01 :ARG0 (d/dog)
	:ARG1 (c2/cat))
```


JAMR-style tab seperated metdata format:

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

# Supported metadata types
The metadata fromat supports matadata tags of the form `# ::label ...` where `label` may be `id`, `snt`, `tok`, `alignmants`, `node`, `edge`, `root`, etc. If `label` is unrecognized it will be stored in the AMR object as an attribute `amr.label`.  
