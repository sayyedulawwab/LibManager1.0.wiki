# Documentation Tool: Sphinx

## Installation and Setup: 

YouTube link: [https://www.youtube.com/watch?v=fX07G5eUSsY](https://www.youtube.com/watch?v=fX07G5eUSsY)

open a command line terminal, cd into the project directory, and run the following commands:

`python -m pip install sphinx`

`sphinx-quickstart docs`

This will present to you a series of questions required to create the basic directory and configuration layout for your project inside the docs folder. To proceed, answer each question as follows:

* >Separate source and build directories (y/n) [n]: Write “y” (without quotes) and press Enter.

* >Project name: Write "project" (without quotes) and press Enter.

* >Author name(s): Write "author" (without quotes) and press Enter.

* >Project release []: Write "1.0.0" (without quotes) and press Enter.

* >Project language [en]: Leave it empty (the default, English) and press Enter.

After the last question, you will see the new docs directory with the following content.

```
docs
├── build
├── make.bat
├── Makefile
└── source
   ├── conf.py
   ├── index.rst
   ├── _static
   └── _templates
```
The purpose of each of these files is:

**build/**

An empty directory (for now) that will hold the rendered documentation.

**make.bat and Makefile**

Convenience scripts to simplify some common Sphinx operations, such as rendering the content.

**source/conf.py**

A Python script holding the configuration of the Sphinx project. It contains the project name and release you specified to sphinx-quickstart, as well as some extra configuration keys.

**source/index.rst**

The root document of the project, which serves as welcome page and contains the root of the “table of contents tree” (or toctree).

Goto **docs/sources/conf.py** and uncomment the following lines and edit them like below:

```python
import os
import sys
sys.path.insert(0, os.path.abspath('..'))
```
Add `sphinx.ext.autodoc` to extensions like below:

```python
extensions = [
  'sphinx.ext.autodoc',
]
```

Now go to terminal and run the following command:

`cd docs`

`sphinx-apidoc -o . ..`

Now go to **docs/source/index.rst** and add `modules` to the file like below

```
Welcome to project's documentation!
===================================

.. toctree::
   :maxdepth: 2
   :caption: Contents:

   modules

Indices and tables
==================

* :ref:`genindex`
* :ref:`modindex`
* :ref:`search`
```

Now at **docs/** run following command:

`./make.bat html` (For windows)


## Source Code Documentation Example:

### Source Code:

![Screenshot 2021-09-11 232127](https://user-images.githubusercontent.com/38081373/132956117-bc9a7da3-8d4f-4413-b710-a4c0b3c753ae.png)
![Screenshot 2021-09-11 232206](https://user-images.githubusercontent.com/38081373/132956123-c08de246-520e-4ab1-8d37-ca6a2b729c55.png)
![Screenshot 2021-09-11 232234](https://user-images.githubusercontent.com/38081373/132956126-2e698d2a-5443-416f-b1e8-8957639a684f.png)
![Screenshot 2021-09-11 232304](https://user-images.githubusercontent.com/38081373/132956128-ec342165-7c3d-4ceb-90bc-74a8ec9089f1.png)

### HTML Documentation:
![screencapture-localhost-5500-docs-build-html-index-html-2021-09-11-23_27_54](https://user-images.githubusercontent.com/38081373/132956217-c94901db-328a-4852-a4a8-e91bb0f9b031.png)
![screencapture-localhost-5500-docs-build-html-addition-html-2021-09-11-23_28_07](https://user-images.githubusercontent.com/38081373/132956221-0da8e555-31e5-409d-9e18-e54a4ce0a0ad.png)
![screencapture-localhost-5500-docs-build-html-subtract-html-2021-09-11-23_28_20](https://user-images.githubusercontent.com/38081373/132956224-1185a614-256f-498e-8c32-eedda8129666.png)
![screencapture-localhost-5500-docs-build-html-multiply-html-2021-09-11-23_28_38](https://user-images.githubusercontent.com/38081373/132956244-3f905b20-b521-42b2-918c-3be9d9b3173f.png)
![screencapture-localhost-5500-docs-build-html-division-html-2021-09-11-23_28_50](https://user-images.githubusercontent.com/38081373/132956249-a70e38d5-d6e2-4d18-b8d1-798e305c745a.png)