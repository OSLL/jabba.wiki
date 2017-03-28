## Generating graphs
### Files
To pass files that graphs will be generated for, and that will be considered the "roots" of the graph, use `--files` parameter.
```
jjv --files maxscale_jobs/build.yaml
```
### Types of graphs
To actually generate a graph, you need to specify which graph you want. Also, you need to specify the yaml root, which is discussed below.

For include graph, use `--include-graph`
```
jjv --files maxscale_jobs/build.yaml --include-graph --yaml-root maxscale_jobs
```

For call graph, use `--call-graph`
```
jjv --files maxscale_jobs/build.yaml --call-graph --yaml-root maxscale_jobs
```

Additional information on specific graphs, see [include graph](https://github.com/OSLL/jenkins_job_builder_visualization/wiki/Include-graph) and [call graph](https://github.com/OSLL/jenkins_job_builder_visualization/wiki/Call-graph)

## What is yaml root?
You need to pass `--yaml-root` parameter, setting directory passed as yaml root. Yaml root is a directory that is considered a "secondary" root of a project. All jobs that are called by a name should be placed in this directory. For example, consider the following project structure
```
maxscale-jekins-jobs/
    maxscale_jobs/
        include/
        build.yaml
        cleanup.yaml
```
Yaml root should be set to `maxscale_jobs`, as this is the directory that contains all the job configs.

## Export name
By default, generated graphs will be called `{file_name}_include.svg` for include graph, and `{file_name}_call.svg` for call graph, where `{file_name}` is a name of the first file passed to `--files`. To set specific name for generated, use `--name`. Note that this will replace `{file_name}`, as `_include` or `_call` suffix will still be presented.

This will generate test_call.svg
```
jjv --files maxscale_jobs/build.yaml --call-graph --yaml-root maxscale_jobs --name test
``