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
![Basic call graph](https://github.com/OSLL/jenkins_job_builder_visualization/blob/issue-52-docs/docs/examples/call_graph/basic_call_graph.png)

### Generating call graph

For generating simple call graph from `build_all.yaml` file, use `--call-graph` option
```
jabba --files maxscale_jobs/build_all.yaml --yaml-root maxscale_jobs --call-graph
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
jabba --files maxscale_jobs/build_all.yaml --yaml-root maxscale_jobs --call-graph --call-parameters same-node
```

![Call with parameters](https://github.com/OSLL/jenkins_job_builder_visualization/blob/issue-52-docs/docs/examples/call_graph/call_graph_with_parameters.png)

### Call display
For different call display options, use `--call-display` parameter. Available options are
- none
- text **(default)**
- edge

#### None
```
jabba --files maxscale_jobs/build_all.yaml --yaml-root maxscale_jobs --call-graph --call-parameters same-node --call-display none
```

![Display none](https://github.com/OSLL/jenkins_job_builder_visualization/blob/issue-52-docs/docs/examples/call_graph/call_graph_with_parameters_display_none.png)

#### Text
```
jabba --files maxscale_jobs/build_all.yaml --yaml-root maxscale_jobs --call-graph --call-parameters same-node --call-display text
```

![Text display](https://github.com/OSLL/jenkins_job_builder_visualization/blob/issue-52-docs/docs/examples/call_graph/call_graph_with_parameters_display_text.png)

#### Edge
```
jabba --files maxscale_jobs/build_all.yaml --yaml-root maxscale_jobs --call-graph --call-parameters same-node --call-display edge
```

![Edge display](https://github.com/OSLL/jenkins_job_builder_visualization/blob/issue-52-docs/docs/examples/call_graph/call_graph_with_parameters_display_edge.png)
