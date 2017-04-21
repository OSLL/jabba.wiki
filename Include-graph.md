## Include graph
Include graph represent configs including each other. For example, here `build_all.yaml` include `value.yaml` as parameters.

```yaml
# build.yaml

- job:
    name: build_all
    parameters:
        - !include 'value.yaml'
```

![Basic include graph](https://github.com/OSLL/jenkins_job_builder_visualization/blob/issue-52-docs/docs/examples/include_graph/build_all.png)

### Generating include graph

For generating simple include graph from `build_all.yaml` file, use --include-graph option

```
jabba --files maxscale_jobs/build_all.yaml --yaml-root maxscale_jobs --include-graph
```