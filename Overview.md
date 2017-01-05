SCrunch is a Pythonic scripting library for cleaning data in Crunch.

In it the two most significant pieces are the Class and Functions helpers introduced to ease up the interaction with the Crunch HTTP API, and the Expression Filter interpreter which provides a nice way to express exclusion and other kind of filters for consumption in Crunch.

# Installation Guide
## Supported Platforms

* Python 2.7
* Python 3.4
* Python 3.5
* Python 3.6

## Supported Installation Methods

### Install using pip

SCrunch is not available through pypi yet, in the meantime you can install the library by [checking out the code](#how-to-check-out-the-code) and then installing it manually, to install it please do the following:

1. [check out the code](#how-to-check-out-the-code)
2. get into the directory: 

  ```
  cd scrunch
  ```
3. execute the `pip install` command:

  ```
  pip install -r requirements.txt
  ```

All done, you should have the latest version of the pycrunch and scrunch libraries installed.

### How to update SCrunch

Updating scrunch requires you to pull all changes committed to the repository and reinstall the library, do it with the following commands:

1. get into the directory: 

  ```
  cd scrunch
  ```

2. pull all changes:

  ```
  git pull origin master
  ```

3. once again, execute the `pip install` command:

  ```
  pip install -r requirements.txt
  ```

### Checking the Installed SCrunch Version

#### Check package version

Package version is available at `scrunch.version.__version__`, check your version with the following piece of code:

```python
>>> import scrunch.version
>>> scrunch.version.__version__
>>> '0.1.0'
```

#### Check revision

When installing from the source code (either from github directly using pip or from your local copy) you are installing the library at a specific revision. Execute the following command to get the revision information:

```
pip freeze|grep scrunch
```

and you will receive the following output:

```
-e git+https://github.com/Crunch-io/scrunch@53e814ff7989fc275442ca98a756da6354488e21#egg=scrunch
```

## Developing SCrunch

Follow the instructions below to setup your local development environment.

### How to check out the code

Clone the git repository from github:

```
git clone https://github.com/Crunch-io/scrunch.git
```

or use your own repository url if you have a fork:

```
git clone https://github.com/YOUR-GITHUB-USERNAME/scrunch.git
```

### How to setup the development environment

Get into the scrunch directory and install all development dependencies

```
cd scrunch
pip install -r dev_requirements.txt
```

### How to run the tests

Now that you have your local copy with all dependencies installed, you can run the test suite using `py.test` and confirm if all is working for you:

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
