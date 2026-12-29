# ReBot Arm DM 机械描述包

<p align="center">
  <strong>
    <a href="./README_zh.md">简体中文</a> &nbsp;|&nbsp;
    <a href="./README.md">English</a>
  </strong>
</p>

本目录是可独立复制的 B601-DM 机械描述资源。RS/DM 总体差异及跨引擎复用说明见上一级 [`README.md`](../README.md)。

**柔性夹爪**　选择 [整臂 URDF](urdf/ReBot_Arm_DM_soft_gripper.urdf) 或 [MuJoCo 场景](mjcf/rebotarm_b601_soft_gripper.xml)。[安装座与夹指网格](meshes/soft_gripper/)已随 DM 目录提供。夹指按未受力刚体处理，滑块零位时两指尖相距约 3.77 mm，沿用标准版惯量和 TCP 参考点。直接设置 MuJoCo 位姿时，左指取 `q`、右指取 `-q`。详见[装配说明及 STEP](../Soft_Gripper/README.md)。

```text
DM/
├── mjcf/                 # MJCF XML 与来源元数据
├── urdf/
│   ├── ReBot_Arm_DM.urdf
│   └── ReBot_Arm_DM_soft_gripper.urdf
└── meshes/
    ├── visual/             # 仅用于 URDF 渲染与配色的分件
    ├── collision/          # URDF 碰撞整件
    ├── shared/             # URDF 渲染与 MuJoCo 碰撞共用
    ├── soft_gripper/       # 柔性夹爪安装座、夹指和分段碰撞
    └── mujoco_collision/   # MuJoCo 夹指分段碰撞网格
```

- `urdf/ReBot_Arm_DM.urdf` 是当前 DM 主模型，包含机械臂与夹爪定义。
- `meshes/visual/` 包含 30 个仅用于 URDF 渲染和配色的分件。
- `meshes/collision/` 包含 10 个 URDF 碰撞整件。
- `meshes/shared/` 包含 4 个由 URDF 渲染和 MuJoCo 碰撞共用的夹指滑块、限位块网格。
- `meshes/mujoco_collision/` 包含 6 个 MuJoCo 使用的左右夹指前、中、后段碰撞网格。
- URDF 使用 `../meshes/...` 相对路径，不依赖 ROS package URI，复制整个 `DM/` 目录即可使用。
- ROS 2 运行时模型仍位于 `reBotArm_ros2_DM/src/rebotarm_bringup/description/`，两处模型更新后应同步核对。

例如，从仓库根目录加载：

```python
from pathlib import Path

urdf_path = Path("DM/urdf/ReBot_Arm_DM.urdf")
```

## MJCF / MuJoCo

完整模型和场景 XML 位于 [`mjcf/`](mjcf/)。复制整个机械臂目录即可保留网格相对路径。模型选择、加载和校验方法见上一级 [MuJoCo 说明](../README.md#mujoco)，来源提交与哈希见 [`../source.json`](../source.json)。现有数字孪生运行工程保持原样。
