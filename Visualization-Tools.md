This page describes the AMR visualization tools in AMR-utils:
- Convert AMR graphs to Latex for paper writing (uses tikz library)
- Display AMR strings as HTML with optional display customization for tokens, nodes, and edges  
    - Compare two files of AMRs to find differences (for parser error analysis)
    - Display AMR alignments for easy readability

## Latex
AMR-utils allows you to read AMRs from a text file and output them as latex diagrams, such as the following.
![latex example](https://github.com/ablodge/amr-utils/blob/master/latex_ex.PNG)

### Colors
The default coloring assigns blue to each node, but the parameter `assign_color` can be used to assign colors using a function. To change a color by hand, just rewrite `\node[red]` as `\node[purple]`, etc.

### Instructions
Run as follows:

`python style.py --latex -f [input file] [output file]`

Add these lines to your latex file:

```
\usepackage{tikz}
\usetikzlibrary{shapes}
```


## HTML
AMR-utils allows you to read AMRs from a text file and output them as html. You can look in `style.css` for an example of styling. 
![html example](https://github.com/ablodge/amr-utils/blob/master/html_ex.PNG)

### Instructions
Run as follows:

`python style.py --html -f [input file] [output file]`

### Customization
You can easily `HTML_AMR.style(amrs)` yourself to get a string of the HTML formatting. This function takes optional parameters `assign_token_color`, `assign_node_color`, and `assign_edge_color` to control color highlighting of tokens, nodes, and edges. Each parameter must be a function of the form `f(amr, n, other_args)` which returns a color term out of 'blue', 'red', 'green', and 'grey' or '' to leave the element unhighlighted. `HTML_AMR.style()` also takes optional parameters `assign_token_desc`, `assign_node_desc`, and `assign_edge_desc` which allow you to specify the mouse-over description text for a given token, node, or edge. See the code in `display_alignments.py` for an example of how to customize these parameters.


## AMR Diff

AMR Diff is a tool for comparing two files of AMRs. It outputs an HTML file of pairs of AMRs displayed together with differences highlighted and a smatch scores displayed at the bottom. We use the code from [SMATCH](https://github.com/snowblink14/smatch) to align AMR nodes in order and calculate scores. The tool is extremely useful for doing error analysis of an AMR parser, allowing users to see exactly where errors in the smatch score come from. The display includes highlighted differences and mouse-over description text explanation of the error.

![amr diff example](https://github.com/ablodge/amr-utils/blob/master/amr_diff_ex.PNG)
### Instructions
Run as follows:

`python amr_diff.py [amr file1] [amr file2] [output file]`


## Display Alignments
AMR-utils also includes a tool for displaying alignments in an easy-to-read format, with highlights and mouse-over description text of which tokens/nodes/edges are aligned.

![display alignments example](https://github.com/ablodge/amr-utils/blob/master/display_align_ex.PNG)
### Instructions
Run as follows:

`python display_alignments.py [amr file] [alignment file] [output file]`
