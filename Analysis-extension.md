## Analysis extension
You can write your own analysis functions to automate additional checks for your Jenkins configs. You can either create simple `.py` file or use external package.

To specify additional analysis functions, use `--export-analysis`
```
jabba --analysis your_function --export-analysis your_module_or_file
```

### Defining analysis functions
Every analysis check is defined as a function that's first argument should always be `options`. `option` is a dictionary and contains all the information about your Jenkins project you might need for the analysis 

- `include_graph` is a full include graph
- `call_graph` is a full call graph
- `synonyms` is a set of synonyms defined by a user (see [synonyms](https://github.com/OSLL/jabba/wiki/Analysis#synonyms))
- `file_index` is a file index of your project (see `doc/` documentation for FileIndex)
- `dep_extractor` is a dependencies extractor (see `doc/` documentation for DepExtractor)

All parameters defined by a user when calling `--analysis` are passed in `**kwargs`.

Every analysis function must return a child of `jabba.analysis.Result` class.

For detailed examples see [JABBA analysis functions](https://github.com/OSLL/jabba/tree/master/jabba/analysis).

### .py file
If you want to define analysis functions in a single `.py` files, all you need to do is to define them and make sure they are importable.

For example, create `jabba_analysis.py` file with the following code

```python
from jabba.analysis import Result

def dummy_check(options, **kwargs):
    return _Result()

class _Result(Result):
    def __str__(self):
        return "Dummy test\n----------\nOK"
```

Now you can use `dummy_check` as any other analysis function
```
jabba --analysis dummy_check --export-analysis path/to/jabba_analysis.py
```

### External module
If you want to use external package as a source of analysis functions, make sure the functions are importable from the package itself. For example, see [JABBA additional analysis functions](https://github.com/missingdays/jabba_analysis).

Let's say `jabba_analysis` package provides `dummy_check` as analysis function. To use it, run
```
jabba --analysis dummy_check --export-analysis jabba_analysis
```