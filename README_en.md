# reBot Arm B601 models

[简体中文](README.md) · [DM guide](DM/README.md) · [RS guide](RS/README.md) · [Wrist cameras](Camera/README.md) · [Soft gripper](Soft_Gripper/README.md)

| B601-DM | B601-RS |
|:--:|:--:|
| [![DM arm](DM/images/dm-arm.png)](DM/README.md) | [![RS arm](RS/images/rs-arm.png)](RS/README.md) |

## Choose one entry point

| Task | DM | RS |
| --- | --- | --- |
| ROS 2, RViz, MoveIt, web and kinematics | [reBot_Arm_DM.urdf](DM/urdf/reBot_Arm_DM.urdf) | [reBot_Arm_RS.urdf](RS/urdf/reBot_Arm_RS.urdf) |
| MuJoCo arm with the standard gripper and seven motors | [dm_arm.xml](DM/mjcf/dm_arm.xml) | [rs_arm.xml](RS/mjcf/rs_arm.xml) |
| MuJoCo tabletop, grasp objects and overhead camera | [dm_grasp_scene.xml](DM/mjcf/dm_grasp_scene.xml) | [rs_grasp_scene.xml](RS/mjcf/rs_grasp_scene.xml) |

**Load just one file.** Each scene includes the corresponding arm. Each arm loads its meshes, contacts and wrist camera definitions. The other arm, optional soft gripper, URDF, development scripts and tests stay unloaded.

## MuJoCo

Run from `reBot_Arm_description/` with `mujoco` installed. Change `RS` to `DM` for the other arm.

```python
from pathlib import Path
import mujoco as mj

arm = "RS"
scene = Path(arm) / "mjcf" / f"{arm.lower()}_grasp_scene.xml"
model = mj.MjModel.from_xml_path(str(scene))
data = mj.MjData(model)
print([model.actuator(i).name for i in range(model.nu)])
mj.mj_step(model, data)
```

- `data.ctrl[0:6]` commands arm torques and `data.ctrl[6]` commands gripper force. Use a controller for position targets. Each arm keeps its own motor limits.
- DM still supports `data.qfrc_applied`. For external-force control alone, keep `data.ctrl[:] = 0` to avoid double actuation. Use joint names to locate DOFs since scenes include free objects.
- Each slide travels 0–50 mm. For direct pose assignment use `q` and `-q` for the two DM fingers and `q` for both RS slides. See the arm guides for pinion coupling.
- The RS scene matches [the RS digital twin](https://github.com/Yang-Ci/reBot_Arm_DigitalTwin_RS/commit/130c65075cfe0116a961e622ef39539331539a1e). It uses a 70° vertical overhead field of view, an elliptic friction cone, `impratio="100"` and `solimp="0.4 0.995 0.0005"` on all three grasp objects.

## Models and shared assets

```text
reBot_Arm_description/
├── DM/              config/  images/  licenses/  meshes/  mjcf/  urdf/
├── RS/              config/  images/  licenses/  meshes/  mjcf/  urdf/
├── Camera/          Four cameras, mounts, textures, contacts and optical poses
├── Soft_Gripper/    Optional kit, source CAD, shared meshes and entry points
├── tools/           Exporters, contact builders, camera selection and verification
├── tests/           Developer regression tests
└── source.json      Sources, revisions and file digests
```

- **Copying models** requires the selected arm and its sibling `Camera/` for MuJoCo. Standard URDF alone needs only `urdf/` and `meshes/` inside the arm directory. URDF mesh paths are relative to the URDF file. The ROS 2 packages generate `package://rebotarm_description/…` paths at build time.
- **Contacts** use `meshes/collision/arm.xml` and `meshes/collision/gripper.xml` per arm. Display meshes live in `meshes/visual/`. Each model retains its own dimensions, joints, inertial data and collision geometry.
- **Wrist cameras** share [Camera](Camera/README.md) definitions for D405, D435i, Gemini 2 and UVC32. DM exposes four fixed optical views. RS defaults to D405 and switches geometry, contacts and optics with [WristCameraAssemblies](tools/wrist_cameras.py).
- **Soft gripper** entry points live under [Soft_Gripper](Soft_Gripper/README.md). These simulate the unloaded rigid shape and inherit the standard mass, inertia and TCP. Calibrate the kit for physical use.

## Development and synchronization

Maintain models and exporters here. Each standalone digital twin carries its own runtime subset. Synchronize the arm and its camera dependencies together. Use `python tools/verify_models.py` to check references and digests. See the [DM](DM/README.md), [RS](RS/README.md) and [camera](Camera/README.md) guides for rebuilding.

[Provenance](source.json) · [RS third-party assets](RS/THIRD_PARTY_MODELS.md) · [DM license](DM/licenses/CERN-OHL-W-2.0.txt) · [Camera sources](Camera/source.json) · [Soft gripper sources](Soft_Gripper/source.json)
