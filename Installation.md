# Installing scrunch

This document covers the steps required to install the library, the method depends on what you want to do with the library. 

Scrunch works with python versions `2.7`, `3.4`, `3.5` and `3.6`.

## Option 1: Installation for Usage

Follow the instructions bellow if all you want to do is to use the library in your scripts:

Scrunch requires the development version of pycrunch to be installed, so install it from the repository:

```
pip install git+https://github.com/Crunch-io/pycrunch#pycrunch
```

Also, install scrunch from the repository to get the latest development version:

```
pip install git+https://github.com/Crunch-io/scrunch#scrunch  
```

Now that scrunch is installed you can use it in your scripting tasks:

```python
from scrunch import connect, get_dataset
site = connect(user="me@mycompany.com", pw="yourpassword")
ds = get_dataset("Example Dataset", site=site)
```

See more information about how to use it in the [Introduction](Introduction) section of this wiki.

## Option 2: Installation for Development

If you want to contribute with the development or run the tests locally, then follow the steps below to setup your local development environment.

### Step 1: Clone the repository

Clone the scrunch git repository from github:

```
git clone https://github.com/Crunch-io/scrunch.git
```

or use your own repository url if you have a fork:

```
git clone https://github.com/YOUR-GITHUB-USERNAME/scrunch.git
```

### Step 3: Install development dependencies

Now get inside your local copy and install all development dependencies

```
cd scrunch
pip install -r dev_requirements.txt
```

### Step 3: Run the tests

Now that you have your local copy with all dependencies installed, run the tests and confirm if all is working for you:

```
py.test
```

This will produce something like the following:
```
Test session starts (platform: darwin, Python 3.6.0, pytest 3.0.5, pytest-sugar 0.8.0)
rootdir: /Users/dmo/tmp/scrunch, inifile: pytest.ini
plugins: sugar-0.8.0, cov-2.4.0, backports.unittest-mock-1.2.1

 scrunch/tests/test_datasets.py ✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓                                               34% ███▍      
 scrunch/tests/test_expressions.py ✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓✓           90% █████████ 
 scrunch/tests/test_recodes.py ✓✓✓✓✓✓✓✓✓✓✓✓                                                       98% █████████▊
 scrunch/tests/test_transformations.py ✓✓                                                         99% █████████▉
 scrunch/tests/test_utilities.py ✓                                                               100% ██████████

-------- coverage: platform darwin, python 3.6.0-candidate-1 ---------
Name                     Stmts   Miss  Cover   Missing
------------------------------------------------------
scrunch/__init__.py          2      0   100%
scrunch/datasets.py        847    193    77%   49-72, 85-97, ..., 1627-1660, 1669
scrunch/expressions.py     346      8    98%   133-136, 220, 446, 493, 507, 513
scrunch/variables.py         4      0   100%
scrunch/version.py           1      0   100%
------------------------------------------------------
TOTAL                     1200    201    83%


Results (3.13s):
     146 passed

```

If you found anything wrong during the installation please open an issue in the [issue tracker](https://github.com/Crunch-io/scrunch/issues) or submit a pull request if you managed to fix it by yourself.