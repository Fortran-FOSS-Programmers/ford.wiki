In addition to the standard Python libraries, the following modules are needed:

- [Jinja2](http://jinja.pocoo.org/docs/dev/)
- [Pygments](http://pygments.org/)
- [toposort](https://pypi.python.org/pypi/toposort)
- [Markdown](https://pythonhosted.org/Markdown/)
- [Beautiful Soup](http://www.crummy.com/software/BeautifulSoup/bs4/doc/)
- [Markdown-Include](https://pypi.python.org/pypi/markdown-include)
- [MD-Environ](https://pypi.python.org/pypi/md-environ)
- [graphviz](https://pypi.python.org/pypi/graphviz) (requires the [Graphviz](http://graphviz.org/) binary to be installed as well)

All of these (except the Graphviz binary) can be installed via pip. If
you [[install FORD|Installation]] itself via pip or spack, the dependencies will be handled
automatically. Optionally, [LXML](http://lxml.de/) may be installed to improve the speed of
search database generation.
