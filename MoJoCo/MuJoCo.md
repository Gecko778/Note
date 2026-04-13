# MuJoCo

The default position is `0 0 0`, the default geom type is `sphere`

`model.ngeom` 所定义的几何体的数量

`geom_rgba` respective color



propagate the values in `mjData`



```python
  # Get the world coordinates of the box corners
  box_pos = data.geom_xpos[model.geom('red_box').id]
  box_mat = data.geom_xmat[model.geom('red_box').id].reshape(3, 3)
  box_size = model.geom_size[model.geom('red_box').id]
  offsets = np.array([-1, 1]) * box_size[:, None]
  xyz_local = np.stack(list(itertools.product(*offsets))).T
  xyz_global = box_pos[:, None] + box_mat @ xyz_local
```

这里的`xyz_global`，也就是世界坐标系；这里也就涉及到了坐标转换。

根据之前学习的坐标转换的相关知识，就是把坐标原点进行**旋转**和**平移**，这里就对应着

`box_pos`: 平移矩阵

`box_mat`: 旋转矩阵

拆解  `xyz_global = box_pos[:, None] + box_mat @ xyz_local`

- `box_mat @ xyz_local`: 本地坐标系进行旋转(旋转矩阵)
- `box_pos[:, None]` : 平移

$X_{world} = p + R* X_{local}$



齐次矩阵

```python
corners_homogeneous = np.ones((4, xyz_global.shape[1]))
corners_homogeneous[:3, :] = xyz_global
```

将世界坐标转化成4维，最底部的一行用1来填充，方便后面直接进行矩阵乘法

`:3` → 前3行（x,y,z）

`:` → 所有列（8个点）



```python
list = [1,2,3,4,5]
print(list[:])
print(list[:3])
print(list[3:])

Output:
[1, 2, 3, 4, 5]
[1, 2, 3]
[4, 5]
```



`MjModel`

```python
model = mujoco.MjModel.from_xml_string(xml)
data = mujoco.MjData(model)
```

`MjSpec`

```python
spec = mj.MjSpec.from_file(humanoid100_file)
model = spec.compile()
data = mj.MjData(model)
```

两者之间的区别

​	`MjModel`直接倒入

​	`MjSpec`是可以对原XML文件进行修改，之后再决定编译与否

Unlike `mj_loadXML` which combines parsing and compiling, when using `mjSpec`, parsing and compiling are separate, allowing for editing steps.





`MjSpec` 不用对XML源文件进行修改，针对XML文件内部的组件，比如遍历<body> -> 选定<geom>，进行进行修改。就比较像前端里面的<p>, <button>这些元素，可以在后端对它们进行批量修改。

另外，如果直接修改XML文件，可能会导致其他正在引用该XML文件的代码受到影响。





```python
leg_model = """
<mujoco>
  <compiler angle="radian"/>

  <default>
    <joint damping="2" type="hinge"/>
    <geom type="capsule"/>
  </default>

  <worldbody>
    <body name="thigh">
      <joint name="hip" axis="0 0 1"/>
      <body name="shin">
        <joint name="knee" axis="0 1 0"/>
      </body>
    </body>
  </worldbody>

  <actuator>
    <position joint="hip" kp="10" name="hip"/>
    <position joint="knee" kp="10" name="knee"/>
  </actuator>
</mujoco>
"""

class Leg(object):
  """A 2-DoF leg with position actuators."""
  def __init__(self, length, rgba):
    self.spec = mj.MjSpec.from_string(leg_model)

    # Thigh:
    thigh = self.spec.body('thigh')
    thigh.add_geom(fromto=[0, 0, 0, length, 0, 0], size=[length/4, 0, 0], rgba=rgba)

    # Hip:
    shin = self.spec.body('shin')
    shin.add_geom(fromto=[0, 0, 0, 0, 0, -length], size=[length/5, 0, 0], rgba=rgba)
    shin.pos[0] = length
```

这里将XML文件里面的元素比如<body>,<joint>“后端”函数获取并且封装到python函数里面，定义给新的参数。

然后再用相关的库对python函数进行修改和动作调整



```python
import mujoco as mj

# 创建模型
spec = mj.MjSpec.from_string("""
<mujoco>
  <worldbody>
    <geom name="box" type="box" size="0.1 0.1 0.1" rgba="1 0 0 1"/>
    <body name="ball" pos="0 0 1">
      <freejoint/>
      <geom type="sphere" size="0.1" rgba="0 0 1 1"/>
    </body>
  </worldbody>
</mujoco>
""")

model = spec.compile()
data = mj.MjData(model)

# 获取元素引用
box_geom = spec.geom("box")
ball_body = spec.body("ball")

# ========== 绑定到 data（动态状态）==========
box_data = data.bind(box_geom)
ball_data = data.bind(ball_body)

print(f"Box position: {box_data.xpos}")      # [0, 0, 0]
print(f"Ball position: {ball_data.xpos}")    # [0, 0, 1]

# 运行仿真
mj.mj_step(model, data)

print(f"Ball new position: {ball_data.xpos}")  # 更新了！[0, 0, 0.98] 左右

# ========== 绑定到 model（静态属性）==========
box_model = model.bind(box_geom)
ball_model = model.bind(ball_body)

print(f"Box size: {box_model.size}")      # [0.1, 0.1, 0.1]
print(f"Box color: {box_model.rgba}")     # [1, 0, 0, 1]
```

`bind()`将底层的数组封装成一个可以直接调用的函数.

比如上面这段代码，在`XML`文件中， `box`和ball`的``pos`分别是默认（没有写具体的`pos`就是默认`(0,0,0)`）和 `pos="0 0 1"`。用`data.bind(box和ball)`之后，直接输出`box和ball.xpos`，也就是`XML`文件中的`pos`。



```
mj.mj_step(model, data)  # 一步仿真
```

┌─────────────────────────────────────────────────────────┐
│  Step 1: 计算所有力                                       │
│  ├── 重力 (默认 -9.81 m/s² 向下)              │
│  ├── 关节驱动力 (来自 ctrl 控制信号)       │
│  ├── 地面接触力                                         │
│  └── 阻尼力                                                │
├─────────────────────────────────────────────────────────┤
│  Step 2: 根据 F=ma 计算加速度                    │
│  └── a = F / m                                            │
├─────────────────────────────────────────────────────────┤
│  Step 3: 积分更新速度和位置                        │
│  ├── v_new = v_old + a * dt                      │
│  └── x_new = x_old + v_new * dt           │
└─────────────────────────────────────────────────────────┘



值得一提的是，所有的视频都是矩阵计算出来的数据被渲染出来的结果。重点是把所有的矩阵计算出来，然后用render函数来渲染出来。



### top_data && top_datas

所以`top_datas`是复制了`top_data`作为状态，之后用`rollout`再对`top_datas`进行多线程处理，从而得到了最后别修改过的`top_datas`。但是`top_data`还是那个初始状态，从来没有变。另外，还有一个问题，为什么这里的`nbatch=100`，`top_datas`最后的输出是20个对象，也就是`len(top_datas)=20`?

答案：`nthread = cpu_count()`CPU threads: 20。`n_batch=100` 也就是每条线程处理5个



### Model && Data

```python
humanoid_model = mujoco.MjModel.from_xml_path(humanoid_path)
humanoid_data = mujoco.MjData(humanoid_model)
```

#### `humanoid_model`  MjModel

**<u>静态</u>** 从`XML`文件中读取出的数据 **物体的"固有属性"**——建好模型后就不会再变的东西。

| 类别       | 具体数据             | 例子                             |
| :--------- | :------------------- | :------------------------------- |
| **几何**   | 形状、大小、颜色     | 头是个球，半径0.1米，红色        |
| **质量**   | 质量、惯性矩阵、质心 | 腿重5kg，转动惯量[0.1, 0.2, 0.1] |
| **关节**   | 类型、活动范围、阻尼 | 膝盖是铰链，范围0-120度，阻尼0.5 |
| **执行器** | 电机参数、增益       | 髋关节电机，最大力100N，kp=10    |
| **碰撞**   | 碰撞几何体、摩擦系数 | 脚与地面摩擦0.8，弹性0.1         |
| **传感器** | 传感器类型、安装位置 | 陀螺仪装在躯干中心               |

代码中的访问方式

```
humanoid_model.nq           # 位置自由度数量（如：27）
humanoid_model.nv           # 速度自由度数量（如：28）
humanoid_model.nu           # 执行器数量（如：21）
humanoid_model.nbody        # 刚体数量（如：13个身体部件）
humanoid_model.opt.timestep # 仿真步长（如：0.002秒）
humanoid_model.geom_size    # 所有几何体的尺寸数组
humanoid_model.body_mass    # 所有刚体的质量数组
```

**关键特性：**

- ✅ **只读**——仿真过程中不能改（要改需重新编译）
- ✅ **可共享**——多个仿真可以用同一个 model
- ✅ **存磁盘**——可以从 XML 文件加载

#### `humanoid_data` MjData

**<u>动态</u>**

**物体的"当前状态"**——每一帧仿真都在更新的实时数据。

| 类别       | 具体数据             | 例子                               |
| :--------- | :------------------- | :--------------------------------- |
| **位置**   | 关节角度、物体位置   | 膝盖弯曲30度，手在(0.5, 0.2, 1.0)  |
| **速度**   | 线速度、角速度       | 躯干下落速度0.5m/s，手臂旋转2rad/s |
| **加速度** | 当前帧计算的加速度   | 腿部加速度[0.1, -9.8, 0.3]         |
| **力**     | 关节力、接触力、外力 | 地面支持力500N，膝关节扭矩10Nm     |
| **传感器** | 实时读数             | 陀螺仪：[0.1, 0.2, 0.0] rad/s      |
| **接触**   | 碰撞点、接触力       | 左脚接触地面，力[100, 0, 400]N     |
| **时间**   | 当前仿真时间         | 3.5秒                              |

代码中的访问方式

```
humanoid_data.time          # 当前时间（如：0.0 → 逐帧增加）
humanoid_data.qpos          # 位置数组 [x, y, z, 四元数, 关节1, 关节2...]
humanoid_data.qvel          # 速度数组 [vx, vy, vz, 角速度x, 角速度y...]
humanoid_data.qacc          # 加速度数组（刚算出来的）
humanoid_data.ctrl          # 执行器控制信号（你输入的）
humanoid_data.xpos          # 所有物体的全局位置（计算后的）
humanoid_data.sensor_data   # 传感器读数（如果模型有传感器）
humanoid_data.contact       # 接触信息数组
```

**关键特性：**

- ✅ **每帧都变**——`mj_step()` 会修改这些值
- ✅ **独立副本**——每个仿真需要独立的 data
- ✅ **内存中的**——不能直接从 XML 加载，必须运行时创建



### rollout's control_spec

#### 1. `control_spec` —— "控制信号说明书"

平时你只告诉机器人 **"关节怎么动"**（ actuator 控制），但你想告诉它更多信息时，需要用 `control_spec` 指明：

```python
control_spec = mjtState.mjSTATE_XFRC_APPLIED  # 我要施加外力！
```

| 控制类型                   | 含义                     | 例子               |
| :------------------------- | :----------------------- | :----------------- |
| `mjSTATE_CTRL`             | 关节执行器控制（默认）   | 膝盖弯曲30度       |
| `mjSTATE_QFRC_APPLIED`     | 广义力（关节力矩）       | 直接掰动关节       |
| **`mjSTATE_XFRC_APPLIED`** | **笛卡尔外力**（重点！） | **像有人推你的头** |
| `mjSTATE_MOCAP_POS`        | 运动捕捉位置             | 强制物体瞬移到某处 |

#### 2. Cartesian Forces（笛卡尔力）vs 关节控制

```python
关节控制（Actuator）：
    你：膝盖电机发力 → 膝盖弯曲 → 身体动
    （间接控制，通过关节）

笛卡尔力（Xfrc）：
    你：直接用手推他的头 → 头动了 → 身体跟着歪
    （直接控制，作用于身体某点）
```

**现实中：** 就像有人从背后推了你一把，不是你自己肌肉发力。

#### 3. `xfrc` 数组结构

```python
xfrc_size = mujoco.mj_stateSize(..., mjSTATE_XFRC_APPLIED)
# 结果 = 3 * nbody（每个刚体都能受力，每个力是3维向量 [Fx, Fy, Fz]）
```

**数据结构：**

```python
xfrc = [F_head_x, F_head_y, F_head_z,   ← 头部受力
        F_torso_x, F_torso_y, F_torso_z, ← 躯干受力
        F_upper_arm_x, ... , ... ,        ← 上臂受力
        ...                               ← 其他部位
       ]
```



```python
xfrc_size = mujoco.mj_stateSize(humanoid_model, mujoco.mjtState.mjSTATE_XFRC_APPLIED)
# 问 MuJoCo："我要施加外力，需要多大的数组？" 答案： 3 × 刚体数量（每个刚体可受一个三维力）
xfrc = np.zeros((nbatch, nstep, xfrc_size))
# (100, 4500, 39) 假设人体有13个刚体 → 13×3=39 含义： 100个机器人，每帧4500步，每个有39个力分量（初始都是0，即不受力）
head_id = humanoid_model.body('head').id # 获取头部id

# Apply a constant but different force to each model
force = np.random.normal(scale=150.0, size=(nbatch, 1, 3)) # 随机水平力，像风在吹，每人受力方向不同
force[:,:,2] = 150  # Fixed vertical force 固定垂直向上力（像气球拉着头）
xfrc[:, :, 3*head_id:3*head_id+3] = force

control_xfrc = np.concatenate((control, xfrc), axis=2)
control_spec = mujoco.mjtState.mjSTATE_XFRC_APPLIED.value

start = time.time()
state, _ = rollout.rollout(humanoid_model, humanoid_datas,
                           initial_states, xfrc, control_spec=control_spec)
end = time.time()

start_render = time.time()
frames = render_many(humanoid_model, humanoid_data, state, framerate,
                     camera=cam, light_pos=[0, 0, 10])
media.show_video(frames, fps=framerate/2) # Show the video at half speed
end_render = time.time()

print(f'Rollout time {end-start:.1f} seconds')
print(f'Render time {end_render-start_render:.1f} seconds')
```



### skip_check

check什么？

#### 1. **形状检查（Shape Check）**

```
# 你传的参数形状对吗？
initial_states.shape  # 应该是 (nbatch, nstate)
control.shape         # 应该是 (nbatch, nstep, ncontrol) 或 (nstep, ncontrol)
```

**检查内容：**

- 数组维度是 2D 还是 3D？
- 第一维长度是否等于 nbatch？
- 第二维长度是否等于 nstep？

#### 2. **类型检查（Type Check）**

```
# 数据类型对吗？
isinstance(model, mujoco.MjModel)  # 是 MuJoCo 模型吗？
isinstance(data, list)             # data 是列表吗？
```

#### 3. **一致性检查（Consistency Check）**

```
# 模型之间兼容吗？
model[0].nq == model[1].nq  # 两个模型的自由度一样吗？
model[0].nu == model[1].nu  # 执行器数量一样吗？
```

#### 4. **自动推断（Inference）**

```
# 你没指定 nbatch？我从 initial_states 的形状推断
nbatch = initial_states.shape[0]

# 你没指定 nstep？我从 control 的形状推断  
nstep = control.shape[1]

# 你只传了一个 model？我自动复制 nbatch 份
if len(models) == 1:
    models = [models[0]] * nbatch  # 自动平铺（tile）
```

#### 5. **内存分配（Allocation）**

```
# 你没传 state 数组？我帮你创建一个
if state is None:
    state = np.zeros((nbatch, nstep, nstate))
```





Chunk_size

打包

数量大时，step长时，打包效率高

但如果是量大，step短，打包的时间>实际计算时间



Reusing threadpools(Rollout class)



Reusing threadpools(Rollout method)



### MJX

MoJoCo XLA 又CPU加速转化为GPU加速

- 数据在CPU上是什么样的格式？在GPU显存上又是什么样的格式？\

JIT python -> GPU编码

- GPU编码又是什么样的？
- 为什么JIT首次编译需要很长时间，但是后续可以瞬间完成？







### LQR

系统性能 执行器作用力 进行 加权并求和

- 调整Q来惩罚**<u>不良性能</u>**对成本的影响 bad performance

- 调整R来惩罚**<u>更大执行力</u>**对成本的影响 actuator effort

性能是根据状态向量来判断的

系统回到0状态的速度越快，性能越好，成本越低；可以通过曲线以下的面积来衡量达到所需状态有多快，这就是积分的作用。

面积越小，性能越好。但是也会有负值的情况，这时候通过平方来取消负值。这会**加大<u>较大误差</u>和<u>小误差</u>在总成本贡献中的权重比例。**

这将成本函数变为二次函数，比如$z=x^2+y^2$这样的函数是凸函数，因此有一个最小值。

- 二次函数受到**线性作用**之后仍会是二次型，因此系统也有一个确定的最小值。

<img src="/Users/gecko/Library/Application Support/typora-user-images/image-20260405200649811.png" alt="image-20260405200649811" style="zoom:25%;" />

- 最后，我们希望能够对每个状态的重要性进行加权，因此矩阵Q不是单个数字，而是有与状态矩阵相同行数的方阵，矩阵Q必须是正定义的(Positive Definite)。当其与状态向量相乘时，**<u>结果为正且非0</u>**并且通常是**<u>元素均为正值</u>**的对角阵。
- 通过调整Q的大小，来调节不同状态的
  - 需要低误差的状态，调高Q值
  - 不太在意的状态，调低Q值

<img src="/Users/gecko/Library/Application Support/typora-user-images/image-20260405202349169.png" alt="image-20260405202349169" style="zoom:25%;" />

- 成本函数的另一半：计算执行器的成本，方法类似：对输入向量的项求平方，确保为正；然后用R矩阵对其进行加权。

