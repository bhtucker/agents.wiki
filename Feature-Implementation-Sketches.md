## Implementation Notes
#### Sketches of how various roadmap things can be accomplished:


### Nx Message Passing Visualization

Getting the per-traversal visualization in Nx is done via something like:

```{python}
pos = nx.spring_layout(pop.graph)

nx.draw_networkx_nodes(pop.graph, pos, node_color='blue', node_size=50)
# returns <matplotlib.collections.PathCollection at 0x10d0ec050>

# draw 12, 20 in different color
nx.draw_networkx_nodes(pop.graph, pos, nodelist=[12, 20], node_color='red', node_size=90)
# returns <matplotlib.collections.PathCollection at 0x10beadf50>

plt.show()
```

### Conditionally-dependent Node Attributes

Current implementation uses attribute independence in two ways:
* ability to draw a value for any attribute on demand (no hierarchy)
* relative simplicity of calculating expected number of edges analytically to pre-compute a density adjuster

Adding this features requires changes to both of these.

One approach:
* draw all node attributes in one go, using something like https://github.com/darius/sketchbook/blob/master/bayes_nets/bayes_prior.py to sample values in the order required by their conditional relationships
* rather than find the number of expected edges based on attribute distributions, first find and store the 'unadjusted' probability of an edge between each dyad, then multiply these edge probabilities by `target_density / mean(unadjusted_dyad_connection_probabilities)` before taking Bernoulli draws at each dyad to determine connectivity

Of course, the `ConfigReader` would need to also support a syntax for conditionally dependent attribute distributions.


### Tracking Learning Stats

The code within environments/nodes should only be concerned with handling tasks / learning, not recording the learning process for analysis!

The pattern for analysis should be that analysis functions inspect the state of environment/nodes.

A ToDo on this front is cutting out `success_lens` tracking from environments and offering a similar function in `analysis`


