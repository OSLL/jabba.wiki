
## Synonyms

If you want to specify synonyms for call parameters, you can use `--synonyms` option. For example, you want to specify what `same-node` and `node-parameters` actually mean the same thing and should be considered the same when analyzing the graph, call

```
jjv --synonyms {same-node, node-parameters}
```

For creating many sets of synonyms, specify each set in curly braces

```
jjv --synonyms {same-node, node-parameters} {a, b, c}
```

When setting synonyms from config, specify each synonym set in array.

This example will result in the same synonyms sets as the above command.

```yaml
# .jjv_config.yaml
synonyms:
    -
        - node-parameters
        - same-node
    -
        - a
        - b
        - c
```