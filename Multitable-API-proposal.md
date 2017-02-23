# Multitables

This document is a draft proposal for supporting multitables in Scrunch. The documentation for multitables can be found at: http://docs.crunch.io/#multitables and http://docs.crunch.io/#multitables163.

## Multitable class

Since datasets can have one or many multitables declared, a Multitable object is required to represent this complex structures. The immediate idea is to have a collection of Multitable objects in the Dataset object, this would allow syntax such as:

```python
ds = get_dataset('My dataset')

mtables = ds.multitables
```

The collection or list `mtables` is an iterable of Multitable (possibly instances of Shoji:Tuple) elements present in the given dataset. Accessing individual multitable elements can be done with; `mtables['Benchmark']`, where `Benchmark` is the name of the multitable we are trying to access. This fits the dictionary interface because multitable names must be unique on a dataset.

A multitable object should allow the editing of itself with the method:

```python
def edit(name=None, template=None, transform=None, is_public=None):
    ...
```

The arguments to this method are described below on the Dataset method `create_multitable`.

### Tabbooks

Tabbooks are exports of the current multitable. In order to keep harmony in the naming with the rest of scrunch we propose a method named `export()`, which receives a path in the filesystem where the exported multitable will be saved. The format by default for the exported file is Excel (.xlsx).

```python
mtbl = ds.multitables['Benchmark']
mtbl.export('/home/Benchmark.xlsx')
```

### Multitable as Dataframe

Multitables should be easily exported to Pandas Dataframe. The Multitable class should expose a method `to_dataframe()` that returns a Pandas dataframe.

## Dataset scope

Multitables are elements that belong in datasets and for that reason the `Dataset` class would required to define a method for declaring new multitables. The proposal is to have a method `create_multitable` that exposes high level syntactic sugar for declaring the contents of the multitable template.

```python
def create_multitable(name, template, transform=None, is_public=false):
    ...
```

Where:
* **name:** A string naming the multitable
* **template:** A dictionary representation of http://docs.crunch.io/#template-query
* **transform:** A dictionary representation of http://docs.crunch.io/#transforming-analyses-for-presentation
* **is_public:** A boolean indicating if other users are allowed to see this multitable.

### template

The template construct should be a list of tuples, where each tuple has a variable name and the expression that represents the function on the variable in the form of an scrunch expression. It needs to be a list in order to preserve ordering, this is important in multitables as they will be shown in order in the UI.

```python
template = [
    ('age', 'age > 7'),
    ('gender', 'gender'),
    ('race', 'race.any([1,2,3]))'    
}
```

### transform

A transform expression is applied to each variable in the multitable. We need it to be a dictionary in order to map it with the variables declared in the `template`:

```python
transform = {
    'gender': [
        {
            "id": 1,
            "name": "18-29",
            "missing": False
        },
        {
            "id": 2,
            "name": "30-44",
            "missing": False
        }
    ]
}
```