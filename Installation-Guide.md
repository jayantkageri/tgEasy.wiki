# Installation Guide
Being a monkey patcher addon for modern Python library, tgEasy's dependencies requires Python 3.6+ to be installed in your system. We recommend using the latest versions of both Python 3 and pip.

## Installing Python 3 and PIP
- Get **Python 3** from https://www.python.org/downloads/ (or with your package manager)
- Get **pip** by following the instructions at https://pip.pypa.io/en/latest/installation/

## Installing tgEasy
- The easiest way to install and upgrade Pyrogram to its latest stable version is by using pip:
```bash
pip3 install -U tgEasy
```

## Verifying
To verify that tgEasy is correctly installed, open a Python shell and import it. If no error shows up you are good to go.
```python
import tgEasy
tgEasy.__version__
```
> '1.2.5'