## 1. 安装Git并拉取仓库
### 方法一：直接下载 ZIP 归档
<img src="https://github.com/user-attachments/assets/adad0f99-6481-4208-b3bb-4173f8b8cdd5" alt="ZIP Archive" width="640px" height="430px">

### 方法二：git 命令行
首先，您需要安装Git来获取仓库代码。可以按照以下步骤进行安装：

1. 前往 [Git官网](https://git-scm.com/) 下载适用于您操作系统的 Git 安装包。
2. 安装完成后，打开命令行工具（Windows：CMD/PowerShell；Mac/Linux：Terminal）。
3. 运行以下命令以克隆仓库：
```bash
git clone https://github.com/EECS4461/Group8.git
```

### 方法三：GitHub Desktop 桌面客户端
  1. 安装 [GitHub Desktop](https://desktop.github.com/)。
  2. 打开后按 `[Ctrl] + [Shift] + [O]` Clone a repo ，输入仓库URL：`https://github.com/EECS4461/Group8.git`。
  3. 选择本地路径，点击克隆。
`` 

---

## 2. 安装Python环境
### 检查Python版本：
终端检查本地 Python 环境版本是否 >= 3.11
```bash
python -V # 或 python3 -V

```
- 如果输出为 `Python 3.11.x` 或更高，跳过安装步骤。
- **如果版本低于3.11**，按以下方法安装：


### 方法一：Python 官方下载最新版本
https://www.python.org/downloads/
下载对应平台安装包

### 方法二：安装Conda来管理Python环境（推荐）

1. 前往 [Anaconda官网](https://www.anaconda.com/products/distribution) 下载并安装Anaconda（包含Conda）。
或安装 [Miniconda](https://docs.conda.io/en/latest/miniconda.html)(轻量版)
2. 安装完成后，打开命令行工具，创建一个新的Conda环境并激活它：

```bash
conda create --name mesa-env python=3.11
conda activate mesa-env
```

---

## 3. 安装依赖

确认方法一之后`Python`和`pip`已经添加到环境变量，或者直接采取方法二，在激活的 Conda 环境中，使用`pip`安装项目所需的依赖：

1. 终端切换工作目录刚刚克隆的仓库目录：

```bash
cd /path/to/Group8
```

2. 运行以下命令安装依赖：

```bash
pip install -r requirements.txt
```
- 如果使用Conda，请确保已激活 `mesa-env` 环境(终端运行 `conda activate mesa-env`)。

---

## 4. 运行Demo

最后，您可以运行项目中的Demo：

1. 在仓库目录中，运行以下命令启动Demo：
- demo_01 with datacollect chart

  该示例演示了数据收集的统计表

```bash

solara run ./src/demo_01.py

```
- 运行后，浏览器会自动打开 `http://localhost:8765`。

- demo_02 Agents in different colors and shapes

  该示例演示了给不同的代理定义形状和颜色

```bash

solara run ./src/demo_02.py

```

现在，您应该可以看到项目的Demo运行在浏览器中。下面请参考 demo 里的实现和 Mesa 官方文档和示例模型，根据[doc/DEL3](https://github.com/EECS4461/Group8/tree/main/docs/Deliverable3)中的两份模拟设计部署指南：[Version 1](https://github.com/EECS4461/Group8/blob/main/docs/Deliverable3/README_CN.md)和 [Version 2](https://github.com/EECS4461/Group8/blob/main/docs/Deliverable3/README_V2.md)
来参与小红书模型的完善！

## 5. Mesa 官方文档 与 示例模型 运行说明
[Mesa 官方入门文档](https://mesa.readthedocs.io/latest/tutorials/intro_tutorial.html)
### 主要参考模型
[Boids Flockers模型](https://mesa.readthedocs.io/latest/examples/basic/boid_flockers.html)

[Epstein 公民暴力模型](https://mesa.readthedocs.io/latest/examples/advanced/epstein_civil_violence.html)

### 示例模型仓库

[小组Fork的示例模型仓库](https://github.com/EECS4461/mesa-examples)

---


## 5. Jupyter Notebook 实时交互试验

Mesa 支持在 Jupyter Notebook 中实时运行和调试模型，方便您修改参数、观察变化并即时可视化结果。以下是操作步骤：

[小组Fork的示例模型仓库](https://github.com/EECS4461/mesa-examples/blob/main/boids_flockers/boids_flockers.ipynb)中的示例 Jupyter Notebook 

### **1. 安装 Jupyter Notebook**
如果尚未安装，请在终端中运行以下命令（确保在 Conda 环境中）：
```bash
# 使用 Conda 安装（推荐）
conda install jupyterlab

# 或使用 pip 安装
pip install jupyterlab
```

### **2. 启动 Jupyter Notebook**
1. 在终端中进入项目目录（克隆的仓库路径）：
   ```bash
   cd /path/to/Group8
   ```
2. 启动 Jupyter Lab：
   ```bash
   jupyter lab
   ```
3. 浏览器会自动打开 `http://localhost:8888`，点击界面中的 `Python 3` 图标新建 Notebook。



### **3. 在 Notebook 中运行 Mesa 模型**
#### 示例：运行自定义模型
1. 在新建的 Notebook 单元格中输入以下代码（以简单代理模型为例）：
```python
from mesa import Model, Agent
from mesa.time import RandomActivation
from mesa.space import MultiGrid
from mesa.visualization.ModularVisualization import ModularServer

# 定义代理类
class SimpleAgent(Agent):
    def __init__(self, unique_id, model):
        super().__init__(unique_id, model)
        
    def step(self):
        print(f"Agent {self.unique_id} 执行动作")

# 定义模型类
class SimpleModel(Model):
    def __init__(self, N=5, width=10, height=10):
        self.num_agents = N
        self.grid = MultiGrid(width, height, True)
        self.schedule = RandomActivation(self)
        
        # 创建代理
        for i in range(self.num_agents):
            a = SimpleAgent(i, self)
            self.schedule.add(a)
            x = self.random.randrange(self.grid.width)
            y = self.random.randrange(self.grid.height)
            self.grid.place_agent(a, (x, y))

    def step(self):
        self.schedule.step()

# 启动 Mesa 可视化服务器（直接在 Notebook 中渲染）
server = ModularServer(SimpleModel, [], "Simple Model", {"N":5, "width":10, "height":10})
server.port = 8521  # 指定端口
server.launch()
```
2. 按下 `Shift + Enter` 运行单元格。
3. **浏览器会自动弹出新标签页** 显示模型可视化界面（若无弹窗，手动访问 `http://localhost:8521`）。



### **4. 实时交互试验**
#### 修改参数并观察变化
1. 在代码中调整模型初始化参数（如 `N=10` 增加代理数量）。
2. **重新运行单元格**（点击单元格后按 `Shift + Enter`）。
3. 刷新浏览器页面即可看到更新后的模型。

#### 添加可视化组件
在模型中添加 `CanvasGrid` 可视化（示例代码）：
```python
from mesa.visualization.modules import CanvasGrid

def agent_portrayal(agent):
    return {"Shape": "circle", "Filled": "true", "r": 0.5, "Color": "red"}

grid = CanvasGrid(agent_portrayal, 10, 10, 500, 500)
server = ModularServer(SimpleModel, [grid], "Simple Model", {"N":5, "width":10, "height":10})
```



### **5. 运行 Mesa 官方示例模型**
#### Boids Flockers（鸟群模拟）
1. 新建 Notebook 单元格，输入以下代码：
```python
from mesa.examples import boid_flockers
from mesa.visualization.ModularVisualization import ModularServer

server = ModularServer(boid_flockers.BoidFlockers, [], "Boids Model", {"population": 10})
server.port = 8522  # 避免端口冲突
server.launch()
```

#### Epstein 公民暴力模型
```python
from mesa.examples import epstein_civil_violence
from mesa.visualization.ModularVisualization import ModularServer

server = ModularServer(epstein_civil_violence.CivilViolenceModel, [], "Epstein Model")
server.port = 8523
server.launch()
```

---

### **常见问题**
1. **Notebook 内核未找到**：
   - 确保在 Conda 环境中启动 Jupyter Lab：激活环境后运行 `conda install ipykernel`。
2. **依赖缺失**：
   - 在 Notebook 单元格中直接安装缺失包：`!pip install package-name`。
3. **可视化不显示**：
   - 检查浏览器是否拦截弹窗，或手动访问 `http://localhost:端口号`。

---

通过 Jupyter Notebook，您可以在不重启程序的情况下快速迭代模型逻辑，是调试和演示的理想工具
