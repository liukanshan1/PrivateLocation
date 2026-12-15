# PrivateLocation

[简体中文](README.zh-CN.md)

Can a service test whether a location overlaps a region during a given time window? This Python prototype reduces that question to a time check and a sequence of encrypted circle comparisons. It simulates two threshold Paillier parties in one process.

## From a boundary to a set of circles

![Circle approximation from the project proposal · 立项申请书中的三角形拟合示例](circle-cover.png)

The proposal illustrates how sampled circles approximate a triangle. [Rectangle.get_circle](PriTrace/location/shapes.py) uses four triangles and divides the requested sample count across them. The default `Rectangle.encrypt` requests 200 circles, or 50 per triangle. Gaps near an edge can affect a query, and a larger sample budget can require more comparisons.

```mermaid
flowchart TD
    A["Query time window"] --> B{"Time check passes?"}
    B -->|No| N["False"]
    B -->|Yes| C["Read next encrypted circle"]
    C --> D{"Squared distance within radius bound?"}
    D -->|Yes| T["True"]
    D -->|No| E{"More circles?"}
    E -->|Yes| C
    E -->|No| N
```

## Why one operand carries a factor of −2

For Cartesian points `p` and `q`, the squared chord distance is

$$
\|p-q\|^2 = \|p\|^2 + \|q\|^2 - 2(p_xq_x+p_yq_y+p_zq_z).
$$

[encLocation](PriTrace/location/location.py) rounds the coordinates and encrypts their squares. A region center uses `neg=True` to encode its linear terms as `−2q`. The query uses ordinary `p`. [sdistance](PriTrace/secomp/secureprotol.py) then needs three secure multiplications and adds the six precomputed squares. Using the same encoding for both operands would change the expression.

## Run the four cases

```sh
python -m pip install numpy matplotlib geopy pycryptodome
python PriTrace/main.py
```

[main.py](PriTrace/main.py) fixes the region window at 10:30–12:30. The last column records one local run in input order.

| Input | Position | Query window | Output |
| --- | --- | --- | --- |
| `uloc1` | Inside | 09:30–11:30 | `True` |
| `uloc2` | Inside | 09:30–10:28 | `False` |
| `uloc3` | Outside | 10:28–11:30 | `False` |
| `uloc4` | Outside | 09:30–10:12 | `False` |

**Interpretation.** Times and radii remain readable. The time helper accepts containment directly and uses a 10-minute default threshold in its partial-overlap branches. Its endpoint differences can exceed the actual overlap. The sample also passes longitude first to a constructor labeled `lat, lon`. Check coordinate order against [utils.py](PriTrace/location/utils.py) before interpreting these cases geographically. The demo uses a 256-bit experimental key.

[Paillier, EUROCRYPT 1999](https://dblp.org/rec/conf/eurocrypt/Paillier99.html) · [Java trajectory index](https://github.com/liukanshan1/PrivateTrace-Core) · [C++ experiments](https://github.com/liukanshan1/PrivateTrace-CoreCPP)
