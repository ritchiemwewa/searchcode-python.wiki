# PyPI
searchcode can be installed from pypi using the command:
```
pip install searchcode-cli
```

## Note
> You can also install it by running `pip install searchcode`
>> `searchcode` is a dummy package that installs `searchcode-cli`

# Build From Source
Or if you wish to build searchcode from source, you can follow these steps:

**1. Clone the repository**
```
git clone https://github.com/rly0nheart/searchcode
```
**2. Move to searchcode directory**
```
cd searchcode
```
**3. Build the .whl file**
Before you start building the .whl, you should first install the build package (if you dont already have it)
```
pip install build
```
Once the build package is installed, you can now run the following command to start building:
```
python -m build
```
**4. Installing .whl**
When building is complete, you will now run the following command to install the built .whl
```
pip install dist/*.whl
```
This will look for a file with the .whl extension and install it

## Note
> On Windows, you will have to explicitly write the full filename of the .whl after dist\ 
