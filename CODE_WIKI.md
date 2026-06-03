# ClayCode Code Wiki

## 项目概述

ClayCode是一个用于自动生成原子级粘土模型的Python软件包，由爱丁堡大学的Hannah Pollak、Matteo Degiacomi和Valentina Erastova开发。该工具基于GROMACS分子模拟软件，能够构建现实的粘土系统模型。

### 主要功能

- 自动构建粘土模型（支持多种粘土类型：IMt、KGa、NAu、SWy等）
- 处理层间离子和溶剂
- 能量最小化
- 生成GROMACS模拟输入文件
- 模拟结果分析和可视化

---

## 项目架构

### 目录结构

```
ClayCode/
├── package/
│   └── ClayCode/
│       ├── __init__.py          # 包初始化，导出核心类
│       ├── __main__.py          # 主入口点
│       ├── addmols/             # 分子添加模块
│       ├── analysis/            # 分析模块
│       ├── builder/             # 模型构建器
│       ├── core/                # 核心类和工具
│       └── data/                # 数据文件（力场、单位细胞等）
├── Tutorial/                    # 教程文件
├── docs/                        # 文档
└── install.sh                   # 安装脚本
```

### 模块职责

| 模块 | 职责 | 核心文件 |
|------|------|----------|
| `core` | 基础类定义、文件处理、参数解析 | `classes.py`, `parsing.py`, `utils.py` |
| `builder` | 粘土模型构建的核心逻辑 | `assembly.py`, `claycomp.py`, `topology.py` |
| `analysis` | 模拟数据分析和可视化 | `core.py`, `zdist.py`, `rdf.py` |
| `addmols` | 向系统添加分子（氨基酸、离子等） | `lib.py`, `consts.py` |
| `data` | 力场数据、单位细胞定义 | `UCS/`, `FF/`, `AA/` |

---

## 核心模块详解

### 1. core 模块

核心模块提供基础类和工具函数，被其他模块广泛使用。

#### 1.1 core.classes - 核心类定义

**文件位置**: [package/ClayCode/core/classes.py](file:///workspace/package/ClayCode/core/classes.py)

**主要类**:

| 类名 | 功能说明 |
|------|----------|
| `BasicPath` | 扩展pathlib.Path，提供文件比较方法（newer/older/larger/smaller） |
| `File` | 文件对象基类 |
| `GROFile` | GROMACS坐标文件处理，封装Universe对象 |
| `ITPFile` | GROMACS拓扑参数文件处理 |
| `MDPFile` | GROMACS模拟参数文件处理 |
| `TOPFile` | GROMACS拓扑文件处理 |
| `ForceField` | 力场数据管理 |
| `Parameter` / `Parameters` | 拓扑参数处理 |
| `MoleculeParameter` | 分子参数处理 |
| `Kwd` / `KwdList` | 关键字匹配工具类 |

**关键方法示例**:

```python
# GROFile核心方法
gro = GROFile("system.gro")
atoms = gro.universe.atoms      # 获取MDAnalysis Universe
gro.universe = new_universe     # 设置新的Universe
gro.write(topology)             # 写入GRO文件
```

#### 1.2 core.parsing - 参数解析

**文件位置**: [package/ClayCode/core/parsing.py](file:///workspace/package/ClayCode/core/parsing.py)

**主要类**:

| 类名 | 功能说明 |
|------|----------|
| `BuildArgs` | 构建参数处理，解析YAML配置文件 |
| `AnalysisArgs` | 分析参数处理 |
| `SiminpArgs` | 模拟输入参数处理 |
| `PlotArgs` | 绘图参数处理 |
| `ArgsFactory` | 参数工厂，根据命令行参数初始化对应类 |

**命令行接口**:

```bash
# 主要子命令
ClayCode builder -f input.yaml      # 构建粘土模型
ClayCode analysis -f input.yaml     # 分析模拟数据
ClayCode plot -f input.yaml         # 绘图
ClayCode siminp -f input.yaml       # 生成模拟输入文件
ClayCode data -f input.yaml         # 添加新的单位细胞数据
```

---

### 2. builder 模块

构建器模块是ClayCode的核心，负责构建完整的粘土模型。

#### 2.1 builder.assembly - 模型组装

**文件位置**: [package/ClayCode/builder/assembly.py](file:///workspace/package/ClayCode/builder/assembly.py)

**主要类**:

| 类名 | 功能说明 |
|------|----------|
| `Builder` | 主构建器类，协调整个构建流程 |
| `Sheet` | 粘土片层处理 |
| `Solvent` | 溶剂处理 |

**Builder类核心方法**:

| 方法 | 功能 |
|------|------|
| `get_solvated_il()` | 构建溶剂化的层间区域 |
| `solvate_clay_sheets()` | 生成层间溶剂 |
| `stack_sheets()` | 堆叠粘土片层 |
| `extend_box()` | 扩展模拟盒子 |
| `solvate_box()` | 溶剂化体相区域 |
| `add_bulk_ions()` | 添加体相离子 |
| `add_il_ions()` | 添加层间离子 |
| `run_em()` | 运行能量最小化 |
| `conclude()` | 完成模型构建 |

**构建流程**:

```
1. write_sheet_crds()      → 生成粘土片层坐标
2. get_solvated_il()       → 生成层间溶剂和离子
3. stack_sheets()          → 堆叠片层
4. extend_box()            → 扩展盒子（如有体相）
5. solvate_box()           → 溶剂化体相
6. add_bulk_ions()         → 添加体相离子
7. run_em()                → 能量最小化
8. conclude()              → 完成并输出
```

#### 2.2 builder.claycomp - 粘土组成处理

**文件位置**: [package/ClayCode/builder/claycomp.py](file:///workspace/package/ClayCode/builder/claycomp.py)

**主要类**:

| 类名 | 功能说明 |
|------|----------|
| `UCData` | 单位细胞数据管理 |
| `UnitCell` | 单个单位细胞处理 |
| `TargetClayComposition` | 目标粘土组成定义 |
| `MatchClayComposition` | 匹配粘土组成 |
| `InterlayerIons` | 层间离子处理 |
| `BulkIons` | 体相离子处理 |

**UCData类属性**:

```python
uc_data = UCData(path, ff=force_field)
uc_data.df              # 单位细胞组成DataFrame
uc_data.occupancies     # 占位率字典
uc_data.charge          # 电荷信息
uc_data.dimensions      # 尺寸信息
```

#### 2.3 builder.topology - 拓扑构建

**文件位置**: [package/ClayCode/builder/topology.py](file:///workspace/package/ClayCode/builder/topology.py)

**主要类**: `TopologyConstructor`

负责构建系统拓扑文件，管理分子类型、原子类型和力场参数。

---

### 3. analysis 模块

分析模块提供模拟结果的分析功能。

**文件位置**: [package/ClayCode/analysis/](file:///workspace/package/ClayCode/analysis/)

**主要文件**:

| 文件 | 功能说明 |
|------|----------|
| `core.py` | 分析核心类 |
| `zdist.py` | z方向距离分析 |
| `rdf.py` | 径向分布函数 |
| `coordination.py` | 配位分析 |
| `peaks.py` | 峰值分析 |
| `aadist.py` | 氨基酸距离分析 |

---

### 4. addmols 模块

添加分子模块用于向系统添加额外分子。

**文件位置**: [package/ClayCode/addmols/](file:///workspace/package/ClayCode/addmols/)

**主要功能**:
- 添加氨基酸分子
- 添加离子
- 支持不同pH条件下的氨基酸质子化状态

---

### 5. data 模块

数据模块包含力场参数和单位细胞定义。

**文件位置**: [package/ClayCode/data/](file:///workspace/package/ClayCode/data/)

**数据结构**:

```
data/
├── data/
│   ├── AA/           # 氨基酸参数（不同pK值）
│   ├── FF/           # 力场文件
│   ├── MDP/          # MDP默认参数
│   └── UCS/          # 单位细胞定义
│       ├── CD11/     # 白云母单位细胞
│       ├── L31/      # 伊利石单位细胞
│       └── TD21/     # 蒙脱石单位细胞
└── config/
    ├── defaults.yaml
    └── user_files.yaml
```

---

## 关键依赖关系

### 核心依赖

| 依赖 | 版本要求 | 用途 |
|------|----------|------|
| Python | >=3.9 | 编程语言 |
| MDAnalysis | - | 分子动力学分析库 |
| pandas | - | 数据处理 |
| numpy | - | 数值计算 |
| GROMACS | - | 分子模拟引擎 |
| zarr | - | 数据存储 |
| dask | - | 并行计算 |

### 模块依赖关系

```
builder/
├── core/classes.py      # 文件处理、参数类
├── core/parsing.py      # 参数解析
├── core/gmx.py          # GROMACS命令封装
└── core/utils.py        # 工具函数

analysis/
├── core/classes.py      # 文件处理
└── data/consts.py       # 常量定义

addmols/
├── core/lib.py          # 核心库函数
└── data/AA/             # 氨基酸数据
```

---

## 项目运行方式

### 安装

```bash
# 克隆仓库
gh repo clone Erastova-group/ClayCode
cd ClayCode

# 运行安装脚本
bash install.sh
```

### 基本使用

```bash
# 构建粘土模型
ClayCode builder -f path/to/input.yaml

# 生成模拟输入文件
ClayCode siminp -f path/to/siminp.yaml

# 分析模拟结果
ClayCode analysis -f path/to/analysis.yaml

# 绘制分析结果
ClayCode plot -f path/to/plot.yaml
```

### 输入文件格式

**YAML输入文件结构**:

```yaml
# builder输入文件示例
SYSNAME: my_clay_system
CLAY_TYPE: NAu-1
BUILD: True
X_CELLS: 3
Y_CELLS: 3
N_SHEETS: 2
IL_SOLV: True
UC_WATERS: 20
BOX_HEIGHT: 60
BULK_SOLV: True
BULK_IONS:
  Na: 0.15
  Cl: 0.15
FF:
  clay: ClayFF_Fe
  water: SPC
  ions: ClayFF_ions
OUTPATH: ./output
```

---

## 扩展开发

### 添加新的单位细胞类型

1. 创建单位细胞目录：`data/data/UCS/NewType/`
2. 添加 `.gro` 和 `.itp` 文件
3. 更新 `data/config/user_files.yaml`
4. 使用 `ClayCode data` 命令添加

### 添加新功能

```python
# 在builder模块中添加新功能示例
from ClayCode.builder.assembly import Builder

class CustomBuilder(Builder):
    def custom_method(self):
        # 自定义逻辑
        pass
```

---

## 测试

测试文件位于 `package/ClayCode/builder/tests/`，包含多个粘土类型的测试用例。

```bash
# 运行测试
cd package/ClayCode/builder/tests
python -m pytest
```

---

## 参考资料

- 项目主页: [claycode.readthedocs.io](https://erastova-group.github.io/ClayCode)
- 论文: Hannah Pollak et al., "Modelling realistic clay systems with ClayCode." arXiv preprint arXiv:2407.18882 (2024)
- 工作坊材料: [ClayCode-workshop](https://github.com/Erastova-group/ClayCode-workshop)

---

**文档版本**: v1.0  
**生成日期**: 2026-06-03  
**基于代码版本**: ClayCode main分支