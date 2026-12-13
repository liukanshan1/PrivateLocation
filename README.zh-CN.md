# PrivateLocation

[English](README.md)

使用门限 Paillier 实现坐标编码与密文空间计算的 Python 科研原型，用于探索如何对密文位置数据进行距离计算与区域归属判断。

## 实现思路

[坐标模块](PriTrace/location/)将经纬度与海拔转换为三维直角坐标，并在加密前预计算坐标平方项。[加密模块](PriTrace/encryption/)实现 Paillier 与定点数编码。[安全计算模块](PriTrace/secomp/secureprotol.py)实现平方距离和区域归属判断等操作。

## 运行示例

使用 Python 3，建议在虚拟环境中安装依赖。从仓库根目录执行：

```sh
python -m pip install numpy matplotlib geopy
python PriTrace/main.py
```

示例在本地生成密钥，对写在脚本中的四组输入进行判断。这些输入覆盖区域内外与时间区间有无重叠的组合，结果输出到终端。脚本在同一进程内使用两份密钥份额和 256 位演示密钥，适用于本地实验。

[PrivateTrace Java](https://github.com/liukanshan1/PrivateTrace-Core) 和 [PrivateTrace C++](https://github.com/liukanshan1/PrivateTrace-CoreCPP) 探索完整轨迹上的密文比较。
