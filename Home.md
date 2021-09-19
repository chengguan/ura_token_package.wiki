[Python Packaging](https://packaging.python.org/tutorials/packaging-projects/)

'''IMPORTANT''': pypi and testpypi are separate services. You need to register and verify email on each of them to use their service.

=== Directory Structure ===
.
├── LICENSE
├── README.md
├── pyproject.toml
├── setup.cfg
├── src
│       ├── ura_token
│       ├── __init__.py
│       └── example.py
└── tests

# For file content, see: https://github.com/chengguan/ura_token_package

===Packaging Python Package===

====Install build:====
<pre>
	python3 -m pip install --upgrade build
</pre>
====Build package:====
<pre>
	python3 -m build
</pre>

====Install twine:====
<pre>
	python3 -m pip install --upgrade twine
</pre>

====Upload package:====
<pre>
	python3 -m twine upload dist/*
</pre>

====Use testpypi for testing:====
<pre>
	python3 -m twine upload --repository testpypi dist/*
</pre>
