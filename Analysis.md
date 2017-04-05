## Analysis mode
To enable analysis mode, use `--analysis` flag. All options for analysis are passed in the format `method:arg1=value:arg2`, where method is the name of the analysis you want to run. You can specify multiple methods per one call.

### Missing call parameters
To make sure that every call has the specific parameter (or the set of parameters) you can use `parameters_present` analysis method. If you specify sets of synonyms, any parameter that is the synonym of the passed parameter will be considered.

For example, every call needs to specify either `same-node` or `node-parameters` option. To check this, you can use the command

```shell
jjv --analysis parameters_present:same-node --synonyms {same-node, node-parameters}
```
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