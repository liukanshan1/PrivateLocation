# PrivateLocation

[简体中文](README.zh-CN.md)

Python research prototype for coordinate encoding and encrypted spatial computations with threshold Paillier. It explores how to check distance and region membership for location data represented as ciphertext.

## Approach

The [location module](PriTrace/location/) converts longitude, latitude, and altitude into three-dimensional Cartesian coordinates and precomputes squared coordinate terms before encryption. The [encryption module](PriTrace/encryption/) implements Paillier and fixed-point encoding. The [secure computation module](PriTrace/secomp/secureprotol.py) implements operations including squared distance and a region-membership check.

## Run the demo

Use Python 3, preferably in a virtual environment. From the repository root:

```sh
python -m pip install numpy matplotlib geopy
python PriTrace/main.py
```

The demo creates keys locally and evaluates four hard-coded examples combining inside/outside positions and overlapping/disjoint time windows. It prints the checks to the console. The script uses both key shares in one process and a 256-bit demo key, so its setup is for local experiments.

[PrivateTrace Java](https://github.com/liukanshan1/PrivateTrace-Core) and [PrivateTrace C++](https://github.com/liukanshan1/PrivateTrace-CoreCPP) explore encrypted comparisons over complete trajectories.
