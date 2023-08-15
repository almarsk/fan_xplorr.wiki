In case you ran into trouble with the installation wizard, feel free to start an issue [here](https://github.com/almarsk/fan_xplorr/issues) or follow these manual installation steps:

The steps that need to be taken are (we assume, that you have successfully navigated inside of
the fan_xplorr folder):

**********MacOS/Linux:************
Making the run scripts executable:
```sh
chmod +x rnm
chmod +x xplor
```

Starting a virtual environment:
```sh
python3 -m venv venv
```

Updating pip of the virtual environment:
```sh
venv/bin/pip install --quiet -U pip
```

Downloading dependencies:
```sh
venv/bin/pip install --quiet -r setup/requirements.txt
```

Downloading the dataset:
```sh
venv/bin/python setup/import_data.py
```

Processing the dataset:
```sh
venv/bin/python setup/process_data_just_words.py
```



***********Windows:***********

Starting a virtual environment:
```sh
python -m venv venv
```

Updating pip of the virtual environment:
```sh
venv\Scripts\pip install --quiet -U pip
```

Downloading dependencies:
```sh
venv\Scripts\pip install --quiet -r setup\requirements.txt
```

Downloading the dataset:
```sh
venv\Scripts\python setup\import_data.py
```

Processing the dataset:
```sh
venv\Scripts\python setup/process_data_just_words.py
```
