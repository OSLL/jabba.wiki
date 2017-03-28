## Call graph

Call graph represent jobs calling each other. For example, here job `A` calls job `B`.

```yaml
- job:
    name: build_all
    builders:
        trigger-builds:
            - project: 'cleanup'
```

That will be represented as a following graph.

```
Insert graph image here
```

### Generating call graph

For generating simple call graph from `build_all.yaml` file, use `--call-graph` option
```
jjv --files maxscale_jobs/build_all.yaml --yaml-root maxscale_jobs --call-graph
```

### Call parameters
Call parameters is what goes in `trigger-builds` section. For example, in file

```yaml
- job:
    name: build_all
    builders:
        trigger-builds:
            - project: 'cleanup'
              condition: UNSTABLE_OR_WORSE
              same-node: True
```
`same-node` and `condition` are call parameters.

For displaying call parameters, use `--call-parameters` option, passing it all call parameters you want to display. For example, if you want to only display `same-node` option, use
```
jjv --files maxscale_jobs/build_all.yaml --yaml-root maxscale_jobs --call-graph --call-parameters same-node
```
Which will generate graph below

```
insert image
```

### Call display
For different call display options, use `--call-display` parameter. Available options are
- none
- text **(default)**
- edge
#### None
```
jjv --files maxscale_jobs/build_all.yaml --yaml-root maxscale_jobs --call-graph --call-parameters same-node --call-display none
```

#### Text
```
jjv --files maxscale_jobs/build_all.yaml --yaml-root maxscale_jobs --call-graph --call-parameters same-node --call-display text
```

#### Edge
```
jjv --files maxscale_jobs/build_all.yaml --yaml-root maxscale_jobs --call-graph --call-parameters same-node --call-display edge
```
