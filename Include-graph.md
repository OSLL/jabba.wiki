## Include graph
Include graph represent configs including each other. For example, here `build_all.yaml` include `value.yaml` as parameters.

```yaml
# build.yaml

- job:
    name: build_all
    parameters:
        - !include 'value.yaml'
```

Which will be represented as the following graph.

```
insert image
```

### Generating include graph

For generating simple include graph from `build_all.yaml` file, use --include-graph option

```
jjv --files maxscale_jobs/build_all.yaml --yaml-root maxscale_jobs --include-graph
```