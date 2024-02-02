Building gradio:

	pip install gradio_client gradio build
	git clone https://github.com/ayan4m1/gradio.git
	cd js/_website
	python generate_jsons/generate.py
	cd ../../
	./build_pypi.sh

OR

	python3 -m build

Glob for matching build artifacts:

	dist/gradio_frp*.{tgz,whl}

To deploy:

 - Get an API key for PyPi, configure ~/.pypirc with it
 - python3 -m build
 - python3 -m pip install --upgrade twine
 - python3 -m twine upload dist/*
