## Documentation
### User documentation
The main source of the user documentation is GitHub Wiki. Any additional documentation, including images for Wiki, should be places on `/docs` directory.
### API documentation
API documentation for code is generated using [Sphinx](http://www.sphinx-doc.org/en/stable/) with Sphinx-apidoc plugin. 

To generate documentation, simply run 
```
./scripts/generate_docs.sh
```
It will generate `html` docs in `doc/_build/html`. For any other target, such as `PDF` or `Latex` see [additional documentation on Sphinx](http://www.sphinx-doc.org/en/stable/tutorial.html)

## Testing

To run all the tests, run the following command
```
./scripts/run_tests.sh
```


### Unit testing
To run only unit tests, run
```
./scripts/run_unit_tests.sh
```

To add new tests, go to job_visualization/test folder.

### Integration testing
To run only integration tests, run
```
./scripts/run_integration_tests.sh
```
It will download all the data needed to run integration tests to `/tmp` folder.

To add new test commands, add them to `integration_test_data/test_commands.txt`.
