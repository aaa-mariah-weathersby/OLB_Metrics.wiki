# pylint

Notes on using pylint to lint python code

## Setup

Install the pylint module using pip:

```
pip install pylint
```

Verified pylint is installed:

```
pylint --version
```

## Setting up pylintrc configuration (optional)

To generate a pylintrc configuration, run the following:

```
pylint --generate-rcfile > pylintrc
```


# Running pylint

## Running pylint against source code

Run pylint against a script:

```
pylint pythonscript.py
```

```
pylint pythonscript.py
No config file found, using default configuration
...
-------------------------------------------------------------------
Your code has been rated at 10.00/10 (previous run: 5.00/10, +5.00)
```

## Running pylint from unittest file

Inside the `unittest.py` file:
```
if __name__ == '__main__':
    from pylint.lint import Run
    Run([__file__], exit=False)
    Run(['pythonscript.py'], exit=False)
    unittest.main()
```

This will run against the `unittest.py` file and the `pythonscript.py` file.