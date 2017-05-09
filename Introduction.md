## What is JABBA?
Jabba is a debugging tool for your Jenkins Job Builder project. You can visualize dependencies between configs or Jenkins Jobs. You can also automatically analyze your project for various problems, such as cyclic dependencies, missing call parameters, or just check what depends on a given config.

## Visualization
Jabba allows you to build two types of graphs
- Include graph shows you `!include` dependencies between your configs
- Call graph shows you `call` dependencies between your jobs

Check [basic usage](https://github.com/OSLL/jabba/wiki/Basic-usage) page for more information

## Analysis
Jabba allows you to automatically find typical errors in your project, like unused configs or the absent of certain parameter in your call configs.

Check [analysis](https://github.com/OSLL/jabba/wiki/Analysis) page for more information.

## Browser interface
There is also [web interface](https://github.com/OSLL/jabba_web_frontend) in active development, that allows you to access almost all Jabba features from your browser window.