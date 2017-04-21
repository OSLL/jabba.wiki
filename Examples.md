> All this example use [maxscale-jenkins-job repository](https://github.com/mariadb-corporation/maxscale-jenkins-jobs) as a source of configs.

## Call graph
Building call graph with call parameters and legend
```
jabba --files maxscale_jobs/build_all.yaml --call-parameters call-order same-node --legend --call-graph --yaml-root maxscale_jobs/
```

![Call graph](https://github.com/OSLL/jenkins_job_builder_visualization/blob/master/docs/examples/advanced/build_all_call.png)

## Include graph
Building include graph with legend
```
jabba --files maxscale_jobs/print_branch_list.yaml --legend --include-graph --yaml-root maxscale_jobs/
```

![Include graph](https://github.com/OSLL/jenkins_job_builder_visualization/blob/master/docs/examples/advanced/print_branch_list.png)

## Analysis
### Unused configs
Analyzing for unused configs
```
jabba --analysis unused_configs --yaml-root maxscale_jobs/
```

![Unused configs](https://github.com/OSLL/jenkins_job_builder_visualization/blob/master/docs/examples/advanced/unused_configs.png)

### Unset parameters
Analyzing for call parameters to be always present
```
jabba --analysis parameters_present:same-node --synonyms {same-node, node-parameters} --yaml-root maxscale_jobs/
```

![Parameters present test](https://github.com/OSLL/jenkins_job_builder_visualization/blob/master/docs/examples/advanced/parameters_present.png)