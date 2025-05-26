### LKH-3 Installation
Based off [Python Wrapper Git Repo](https://github.com/ben-hudson/pylkh)

To install LKH-3 perform the following steps:

In your workspace source directory run:
```bash
cd your_workspace/src
```
```bash
wget http://akira.ruc.dk/~keld/research/LKH-3/LKH-3.0.6.tgz
tar xvfz LKH-3.0.6.tgz
cd LKH-3.0.6
```

Build the Library
```bash
make
# Copy it to a location in your path so that the Python wrapper can call
sudo cp LKH /usr/local/bin
# Then install the Python Wrapper
pip install lkh
```