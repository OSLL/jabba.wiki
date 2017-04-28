> Please note that `yaml-root` parameter is omited in the examples below for simplicity, but it still needs to be specified.

## Analysis mode
To enable analysis mode, use `--analysis` flag. All options for analysis are passed in the format `method:arg1=value:arg2`, where method is the name of the analysis you want to run. You can specify multiple methods per one call.

### Missing call parameters
To make sure that every call has the specific parameter (or the set of parameters) you can use `parameters_present` analysis method. If you specify sets of synonyms, any parameter that is the synonym of the passed parameter will be considered.

For example, every call needs to specify either `same-node` or `node-parameters` option. To check this, you can use the command

```shell
jabba --analysis parameters_present:same-node --synonyms {same-node, node-parameters}
```

### Cyclic dependencies
To check if there is a cyclic dependency in your job calls, run
```shell
jabba --analysis cyclic_deps
```

### What depends on this config
To check what config files depend on the list of configs, run
```shell
jabba --analysis depends_on:file1.yml:file2.yml
```

To build a graph of these dependencies, add `graph=output_filename` 
```shell
jabba --analysis depends_on:file1.yml:file2.yml:graph=depends_on_file1_or_file2
```
This will produce `depends_on_file1_or_file2.svg`

### Unused configs
To check if you have configs that no other config includes, run
```
jabba --analysis unused_configs
```
All job configs are considered to be used.

## Synonyms

If you want to specify synonyms for call parameters, you can use `--synonyms` option. For example, you want to specify what `same-node` and `node-parameters` actually mean the same thing and should be considered the same when analyzing the graph, call

```
jabba --synonyms {same-node, node-parameters}
```

For creating many sets of synonyms, specify each set in curly braces

```
jabba --synonyms {same-node, node-parameters} {a, b, c}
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

###  Writing your own analysis functions
See [analysis extensions](https://github.com/OSLL/jabba/wiki/Analysis-extension)