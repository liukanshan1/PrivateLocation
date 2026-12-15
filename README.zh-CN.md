# PrivateLocation

[English](README.md)

如何判断一个位置是否在给定时段内与某片区域相交？这个 Python 原型先判断时间，再逐个比较加密圆。程序在同一进程中模拟门限 Paillier 的两个参与方。

## 从区域边界到圆集合

![Circle approximation from the project proposal · 立项申请书中的三角形拟合示例](circle-cover.png)

申请书原图展示了如何用采样圆近似三角形。[Rectangle.get_circle](PriTrace/location/shapes.py) 将采样预算分配给四个三角形。`Rectangle.encrypt` 默认请求 200 个圆，每个三角形 50 个。边缘空隙可能影响查询结果，增加采样量也可能增加比较次数。

```mermaid
flowchart TD
    A["查询时间窗"] --> B{"通过时间判断？"}
    B -->|否| N["False"]
    B -->|是| C["读取下一个加密圆"]
    C --> D{"距离平方满足半径条件？"}
    D -->|是| T["True"]
    D -->|否| E{"还有圆？"}
    E -->|是| C
    E -->|否| N
```

## 为什么一侧坐标乘以 −2

三维直角坐标下，两点 `p` 和 `q` 的弦长平方为

$$
\|p-q\|^2 = \|p\|^2 + \|q\|^2 - 2(p_xq_x+p_yq_y+p_zq_z).
$$

[encLocation](PriTrace/location/location.py) 对坐标取整并加密各自的平方项。区域圆心用 `neg=True` 将一次项编码成 `−2q`，查询端使用普通的 `p`。[sdistance](PriTrace/secomp/secureprotol.py) 只需做三次安全乘法，再加上六个预计算平方项。两侧若用相同编码，计算式就会改变。

## 运行四组样例

```sh
python -m pip install numpy matplotlib geopy pycryptodome
python PriTrace/main.py
```

[main.py](PriTrace/main.py) 将区域时段设为 10:30–12:30。末列按输入顺序记录了一次本地运行结果。

| 输入 | 位置 | 查询时间窗 | 输出 |
| --- | --- | --- | --- |
| `uloc1` | 区域内 | 09:30–11:30 | `True` |
| `uloc2` | 区域内 | 09:30–10:28 | `False` |
| `uloc3` | 区域外 | 10:28–11:30 | `False` |
| `uloc4` | 区域外 | 09:30–10:12 | `False` |

**结果边界。** 时间和半径保持明文。时间函数直接接受包含关系，在部分重叠分支中使用默认 10 分钟阈值。该分支计算的端点差可能大于实际交集时长。示例还把经度放在首位传给形参标为 `lat, lon` 的构造函数。做地理精度分析前应对照 [utils.py](PriTrace/location/utils.py) 核对坐标顺序。演示使用 256 位实验密钥。

[Paillier, EUROCRYPT 1999](https://dblp.org/rec/conf/eurocrypt/Paillier99.html) · [Java trajectory index](https://github.com/liukanshan1/PrivateTrace-Core) · [C++ experiments](https://github.com/liukanshan1/PrivateTrace-CoreCPP)
