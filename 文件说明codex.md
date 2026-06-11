# LIBERO 数据集文件说明

本文记录本仓库中 LIBERO 数据集的默认放置位置、任务文件命名、HDF5 数据格式和一个 `pick black bowl` 示例。说明基于当前仓库源码分析，不依赖本地已经下载好的真实数据文件。

## 1. 数据集默认位置

LIBERO 的路径配置由 `libero/libero/__init__.py` 管理。默认数据集根目录是：

```text
LIBERO/libero/datasets/
```

本仓库已经创建了这个目录框架：

```text
libero/datasets/
├── libero_spatial/
├── libero_object/
├── libero_goal/
├── libero_10/
└── libero_90/
```

训练代码读取数据时，会先确定 `cfg.folder`。如果配置里没有显式指定，就使用 `get_libero_path("datasets")`。随后每个任务的数据文件路径由 benchmark 代码拼出：

```text
<datasets_root>/<task_suite>/<task_name>_demo.hdf5
```

例如：

```text
libero/datasets/libero_spatial/pick_up_the_black_bowl_from_table_center_and_place_it_on_the_plate_demo.hdf5
```

## 2. 数据集套件和任务数量

LIBERO 官方数据集按 suite 组织：

```text
libero_spatial/  # 10 个空间泛化任务
libero_object/   # 10 个物体泛化任务
libero_goal/     # 10 个目标泛化任务
libero_90/       # LIBERO-100 中的 90 个预训练任务
libero_10/       # LIBERO-100 中的 10 个下游 lifelong learning 任务
```

注意：官方下载参数里有 `libero_100`，但训练代码实际使用的是 `libero_90` 和 `libero_10` 两个目录。也就是说，`libero_100` 是下载包 / 总称，运行时目录是拆开的。

## 3. 单个任务文件命名

每个任务通常对应三个相关文件：

```text
BDDL 文件:
libero/libero/bddl_files/<suite>/<task_name>.bddl

初始状态文件:
libero/libero/init_files/<suite>/<task_name>.pruned_init

演示数据文件:
libero/datasets/<suite>/<task_name>_demo.hdf5
```

其中 BDDL 文件描述任务语言、场景区域、物体初始状态和目标条件；`.pruned_init` 保存可复现的初始状态；`*_demo.hdf5` 保存人类遥操作演示轨迹。

## 4. HDF5 文件顶层结构

官方转换脚本 `scripts/create_dataset.py` 写出的 HDF5 大致结构如下：

```text
<task_name>_demo.hdf5
└── data
    ├── attrs
    │   ├── env_name
    │   ├── problem_info
    │   ├── macros_image_convention
    │   ├── bddl_file_name
    │   ├── bddl_file_content
    │   ├── env_args
    │   ├── num_demos
    │   └── total
    ├── demo_0
    ├── demo_1
    ├── ...
    └── demo_N
```

可选情况下，文件里还可能有：

```text
mask/
```

`mask` 用于保存 train / valid 等过滤后的 demo key 列表；如果没有 `mask`，读取脚本默认使用 `data` 下所有 `demo_*`。

## 5. `data` 组元数据

`data.attrs` 中比较重要的字段：

| 字段 | 含义 |
| --- | --- |
| `env_name` | 环境名称 |
| `problem_info` | JSON 字符串，包含任务 domain、problem、language instruction 等信息 |
| `macros_image_convention` | 图像通道约定 |
| `bddl_file_name` | 生成该数据集时使用的 BDDL 文件路径 |
| `bddl_file_content` | BDDL 文件内容快照 |
| `env_args` | JSON 字符串，保存重建环境所需参数 |
| `num_demos` | 轨迹数量 |
| `total` | 全部轨迹 transition 总数 |

`scripts/get_dataset_info.py` 会读取 `problem_info`，并打印：

```text
language instruction
total transitions
total trajectories
trajectory length statistics
action min / max
env metadata
dataset structure
```

## 6. 单条演示轨迹结构

每条轨迹是 `data/demo_i`：

```text
data/demo_i/
├── attrs
│   ├── num_samples
│   ├── model_file
│   └── init_state
├── obs/
│   ├── agentview_rgb
│   ├── eye_in_hand_rgb
│   ├── gripper_states
│   ├── joint_states
│   ├── ee_states
│   ├── ee_pos
│   └── ee_ori
├── actions
├── states
├── robot_states
├── rewards
└── dones
```

常见字段含义：

| 字段 | 含义 |
| --- | --- |
| `obs/agentview_rgb` | 第三视角 RGB 图像，默认生成尺寸为 128 x 128 |
| `obs/eye_in_hand_rgb` | 机器人腕部相机 RGB 图像，默认生成尺寸为 128 x 128 |
| `obs/gripper_states` | 夹爪状态 |
| `obs/joint_states` | 机器人关节状态 |
| `obs/ee_states` | 末端执行器状态，通常由位置和姿态拼接 |
| `obs/ee_pos` | 末端执行器位置 |
| `obs/ee_ori` | 末端执行器姿态 |
| `actions` | 每一步动作 |
| `states` | MuJoCo 扁平化状态 |
| `robot_states` | 机器人状态向量 |
| `rewards` | 奖励，脚本里通常最后一步为 1，其余为 0 |
| `dones` | episode 结束标记，最后一步为 1，其余为 0 |
| `attrs/model_file` | 当前轨迹使用的 MuJoCo XML |
| `attrs/init_state` | 当前轨迹初始状态 |
| `attrs/num_samples` | 当前轨迹长度 |

当前默认训练配置 `libero/configs/data/default.yaml` 使用的 observation key 是：

```yaml
rgb: ["agentview_rgb", "eye_in_hand_rgb"]
depth: []
low_dim: ["gripper_states", "joint_states"]
```

也就是说，默认训练主要读两个 RGB 相机和低维的夹爪 / 关节状态，动作标签读 `actions`。

## 7. `pick black bowl` 示例

以 LIBERO-Spatial 中的任务为例：

```text
task suite:
libero_spatial

task name:
pick_up_the_black_bowl_from_table_center_and_place_it_on_the_plate

BDDL:
libero/libero/bddl_files/libero_spatial/pick_up_the_black_bowl_from_table_center_and_place_it_on_the_plate.bddl

dataset:
libero/datasets/libero_spatial/pick_up_the_black_bowl_from_table_center_and_place_it_on_the_plate_demo.hdf5
```

该 BDDL 文件里的自然语言任务是：

```text
Pick the akita black bowl from table center and place it on the plate
```

从任务名和 BDDL 可以读出：

```text
物体: akita black bowl
起点: table center
目标: plate
任务类型: pick-and-place
suite: libero_spatial
```

如果数据文件已经放好，这个任务的 HDF5 路径应该是：

```text
libero/datasets/libero_spatial/pick_up_the_black_bowl_from_table_center_and_place_it_on_the_plate_demo.hdf5
```

理论上，里面会有多条演示轨迹：

```text
data/demo_0
data/demo_1
...
```

每条 `demo_i` 表示一次完整的人类遥操作演示。一个训练样本通常可以理解为：

```text
输入:
  当前或连续若干帧 observation
  - agentview_rgb
  - eye_in_hand_rgb
  - gripper_states
  - joint_states
  - task language embedding

监督目标:
  actions
```

换句话说，模型学习的是：看到“从桌面中心拿起黑碗并放到盘子上”的视觉状态和语言任务后，预测下一步机器人动作。

## 8. 如何检查一个下载好的数据文件

如果你已经把文件放到正确目录，可以运行：

```bash
python scripts/get_dataset_info.py \
  --dataset libero/datasets/libero_spatial/pick_up_the_black_bowl_from_table_center_and_place_it_on_the_plate_demo.hdf5
```

如果想打印所有 demo 的详细结构：

```bash
python scripts/get_dataset_info.py \
  --dataset libero/datasets/libero_spatial/pick_up_the_black_bowl_from_table_center_and_place_it_on_the_plate_demo.hdf5 \
  --verbose
```

如果要全局检查 LIBERO 数据集完整性，可以运行：

```bash
python scripts/check_dataset_integrity.py
```

注意：完整性脚本读取的是 `get_libero_path("datasets")` 指向的位置。如果你的 `~/.libero/config.yaml` 里 `datasets` 指向别处，它会检查那个位置，而不一定是当前仓库的 `libero/datasets/`。

## 9. 手动塞数据时的规则

下载并解压官方压缩包后，最终应保证：

```text
libero/datasets/<suite>/<task_name>_demo.hdf5
```

不要多套一层无关目录。例如下面这种结构会导致训练代码找不到文件：

```text
libero/datasets/libero_spatial/libero_spatial/<task_name>_demo.hdf5
libero/datasets/libero_100/<task_name>_demo.hdf5
```

对于 LIBERO-100，应该确认它最终拆成：

```text
libero/datasets/libero_90/*.hdf5
libero/datasets/libero_10/*.hdf5
```

而不是只放在：

```text
libero/datasets/libero_100/
```
