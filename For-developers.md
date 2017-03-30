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