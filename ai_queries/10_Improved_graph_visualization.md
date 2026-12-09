You have been helping me with this project: <https://github.com/Eumaeus/Syntactile>. 

It is a tool for allowing students and scholars to analyze the syntax of Ancient Greek sentences and serialize those analyses in a way that can be usefully compared, visualized, aligned with their source texts and thus used in various ways.

The current implementation uses `Vis.js` to display the graph. I am not perfectly satisfied with how it lays out a graph and would like to consider swapping in another option. 

My complaints with `Vis.js`:

- Nodes often seem to be placed strangely and inefficiently.
- Edges often cross, or are so close as to make their labels illegible.

From brief reading, it seems that a combination of `ELKjs` + `D3` might offer the best flexibility, since  *most* of my graphs are "trees", but a few end up being "flow graphs", when there are coordinating conjunctions in a sentence.

What would you suggest, if we were to replace the graph-rendering for Syntactile?