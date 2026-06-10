# FAST-LIO-SAM-QN / FAST-LIO-Localization-QN 参数调优指南

## 使用流程

```
1. FAST-LIO-SAM-QN  建图 → 生成 .bag + .pcd
2. FAST-LIO-Localization-QN  定位 → 加载 .bag 实时定位
```

---

## 一、FAST-LIO-SAM-QN（建图）

配置文件：`fast_lio_sam_qn/config/config.yaml`

### 1.1 基础参数

| 参数 | 默认值 | 室内推荐 | 影响的输出 | 说明 |
|------|--------|----------|-----------|------|
| `basic.map_frame` | `"map"` | `"map"` | TF 坐标系 | 一般不需要改 |
| `basic.loop_update_hz` | `2.0` | `2.0` | 回环检测频率 | 2Hz 够用，增大不会明显提升效果 |
| `basic.vis_hz` | `1.0` | `1.0` | RViz 刷新频率 | 仅影响可视化，不影响建图质量 |

### 1.2 关键帧参数

| 参数 | 默认值 | 室内推荐 | 影响的输出 | 说明 |
|------|--------|----------|-----------|------|
| `keyframe.keyframe_threshold` | `1.5` | `1.0` | 关键帧生成间距 (m) | 越小关键帧越密，回环检测机会越多，但内存和计算量增大 |
| `keyframe.num_submap_keyframes` | `10` | `10` | 子图合并的关键帧数 | 用于 scan-to-submap 匹配，一般不改 |
| `keyframe.enable_submap_matching` | `false` | `false` | 是否启用子图级匹配 | 开启后计算量增大，一般场景不需要 |

### 1.3 回环检测参数

| 参数 | 默认值 | 室内推荐 | 影响的输出 | 说明 |
|------|--------|----------|-----------|------|
| `loop.loop_detection_radius` | `35.0` | `20.0` | 回环候选搜索半径 (m) | 室内空间小，缩小可减少误匹配 |
| `loop.loop_detection_timediff_threshold` | `30.0` | `30.0` | 回环时间间隔阈值 (sec) | 两个关键帧时间差 > 此值才可能是回环，防止相邻帧误判 |

### 1.4 匹配分辨率

| 参数 | 默认值 | 室内推荐 | 影响的输出 | 说明 |
|------|--------|----------|-----------|------|
| `quatro_nano_gicp_voxel_resolution` | `0.3` | `0.2` | 匹配时点云体素大小 | **核心参数**。越小匹配越精细，但计算量立方级增长。室内结构细，建议 0.2 |
| `save_voxel_resolution` | `0.3` | `0.2` | 保存地图的体素大小 | 仅影响输出 .pcd 的密度，不影响匹配精度 |

### 1.5 Nano-GICP 参数

| 参数 | 默认值 | 室内推荐 | 影响的输出 | 说明 |
|------|--------|----------|-----------|------|
| `nano_gicp.thread_number` | `0` | `0` | 线程数 | 0 = 自动使用全部核心 |
| `nano_gicp.icp_score_threshold` | `1.5` | `1.0` | 回环接受阈值 | **关键参数**。Score < 此值才接受回环。越小越严格，减少误匹配但可能漏检 |
| `nano_gicp.correspondences_number` | `15` | `15` | KNN 邻居数 | 用于法向量估计，一般不改 |
| `nano_gicp.max_iter` | `32` | `32` | 最大迭代次数 | ICP 收敛一般不需要 32 次 |
| `nano_gicp.transformation_epsilon` | `0.01` | `0.01` | 变换收敛阈值 | 迭代终止条件 |
| `nano_gicp.euclidean_fitness_epsilon` | `0.01` | `0.01` | 欧式适应度阈值 | 迭代终止条件 |
| `nano_gicp.ransac.max_iter` | `5` | `5` | RANSAC 迭代次数 | 外点剔除 |
| `nano_gicp.ransac.outlier_rejection_threshold` | `1.0` | `1.0` | RANSAC 外点阈值 (m) | 距离 > 此值的点对被视为外点 |

### 1.6 Quatro 参数

| 参数 | 默认值 | 室内推荐 | 影响的输出 | 说明 |
|------|--------|----------|-----------|------|
| `quatro.enable` | `true` | `true` | 是否启用 Quatro | false 则退化为 FAST-LIO-SAM-N（仅 Nano-GICP） |
| `quatro.optimize_matching` | `true` | `true` | 优化匹配模式 | 仅使用阈值内的对应点，加速且减少误匹配 |
| `quatro.distance_threshold` | `35.0` | `20.0` | 优化匹配搜索半径 (m) | 室内缩小，需与 `loop_detection_radius` 保持一致 |
| `quatro.max_correspondences` | `500` | `500` | 最大对应点数 | 越大越精确但越慢 |
| `quatro.fpfh_normal_radius` | `0.9` | `0.6` | FPFH 法向量搜索半径 | **必须 = 2.5~3.0 × voxel_resolution** |
| `quatro.fpfh_radius` | `1.5` | `1.0` | FPFH 特征搜索半径 | **必须 = 5.0 × voxel_resolution** |
| `quatro.estimating_scale` | `false` | `false` | 是否估计尺度变化 | 一般不需要 |
| `quatro.noise_bound` | `0.3` | `0.2` | 测量噪声上界 | **必须在 v/2 ~ v 之间**（v = voxel_resolution） |
| `quatro.rotation.num_max_iter` | `50` | `50` | 旋转估计最大迭代 | 一般 < 20 次就收敛 |
| `quatro.rotation.gnc_factor` | `1.4` | `1.4` | 非线性增长控制 | 越大非线性增长越陡 |
| `quatro.rotation.rot_cost_diff_threshold` | `0.0001` | `0.0001` | 旋转收敛阈值 | 迭代终止条件 |

### 1.7 结果保存

| 参数 | 默认值 | 室内推荐 | 影响的输出 | 说明 |
|------|--------|----------|-----------|------|
| `result.save_map_pcd` | `true` | `true` | 保存 .pcd 地图 | 建图结束后自动生成 |
| `result.save_map_bag` | `true` | `true` | 保存 .bag 地图 | **Localization-QN 必须用此文件** |
| `result.save_in_kitti_format` | `true` | `true` | 保存 KITTI 格式轨迹 | 用于评估精度 |
| `result.seq_name` | `"sequence"` | 自定义 | 序列名 | 输出文件夹名 |

---

## 二、FAST-LIO-Localization-QN（定位）

配置文件：`fast_lio_localization_qn/config/config.yaml`

### 2.1 基础参数

| 参数 | 默认值 | 室内推荐 | 影响的输出 | 说明 |
|------|--------|----------|-----------|------|
| `basic.map_frame` | `"map"` | `"map"` | TF 坐标系 | 一般不需要改 |
| `basic.map_match_hz` | `2.0` | `2.0` | 匹配 timer 频率 | 2Hz 足够室内场景 |
| `basic.saved_map` | 路径 | 修改为实际路径 | 加载的 .bag 地图 | **必须指向 SAM-QN 生成的 .bag 文件** |
| `basic.visualize_voxel_size` | `0.3` | `0.2` | `/saved_map` 点云密度 | 仅影响可视化，不影响匹配精度 |

### 2.2 关键帧参数

| 参数 | 默认值 | 室内推荐 | 影响的输出 | 说明 |
|------|--------|----------|-----------|------|
| `keyframe.keyframe_threshold` | `1.5` | `1.0` | 关键帧间距 (m) | 与建图时保持一致 |
| `keyframe.num_submap_keyframes` | `5` | `5` | 子图合并关键帧数 | 比建图时小，定位不需要太大的子图 |

### 2.3 匹配参数

| 参数 | 默认值 | 室内推荐 | 影响的输出 | 说明 |
|------|--------|----------|-----------|------|
| `match.match_detection_radius` | `35.0` | `20.0` | 匹配搜索半径 (m) | 室内缩小，减少误匹配 |
| `match.quatro_nano_gicp_voxel_resolution` | `0.3` | `0.2` | 匹配体素大小 | 与建图时保持一致 |

### 2.4 Nano-GICP 参数

| 参数 | 默认值 | 室内推荐 | 影响的输出 | 说明 |
|------|--------|----------|-----------|------|
| `nano_gicp.icp_score_threshold` | `1.0` | `1.0` | 匹配接受阈值 | Score < 此值才 accepted，越小越严格 |
| `nano_gicp.max_correspondence_distance` | `35.0` | `20.0` | 最大对应点距离 (m) | **自动 = 1.5 × match_detection_radius**，源码中硬编码 |

### 2.5 Quatro 参数

| 参数 | 默认值 | 室内推荐 | 影响的输出 | 说明 |
|------|--------|----------|-----------|------|
| `quatro.enable` | `true` | `true` | 是否启用 Quatro | 建议保持 true |
| `quatro.distance_threshold` | `30.0` | `20.0` | 优化匹配搜索半径 | 与 `match_detection_radius` 保持一致 |
| `quatro.max_correspondences` | `350` | `350` | 最大对应点数 | 定位时比建图小一些 |
| `quatro.fpfh_normal_radius` | `0.6` | `0.5` | FPFH 法向量半径 | **必须 = 2.5~3.0 × voxel_resolution** |
| `quatro.fpfh_radius` | `0.9` | `1.0` | FPFH 特征半径 | **必须 = 5.0 × voxel_resolution** |
| `quatro.noise_bound` | `0.3` | `0.2` | 测量噪声上界 | **必须在 v/2 ~ v 之间** |

---

## 三、FAST-LIO（激光里程计）

配置文件：`third_party/FAST_LIO/config/avia.yaml`（Livox）

| 参数 | 默认值 | 室内推荐 | 说明 |
|------|--------|----------|------|
| `common.lid_topic` | `"/livox/lidar"` | 按实际修改 | 雷达点云话题 |
| `common.imu_topic` | `"/livox/imu"` | 按实际修改 | IMU 话题 |
| `preprocess.lidar_type` | `1` | `1` | 1=Livox, 2=Velodyne, 3=Ouster |
| `preprocess.scan_line` | `4` | 按实际修改 | 扫描线数（Avia=4, Mid-360=12） |
| `preprocess.blind` | `0.1` | `0.1` | 盲区距离 (m)，过滤近距离噪点 |
| `mapping.acc_cov` | `0.1` | `0.1` | 加速度计协方差 |
| `mapping.gyr_cov` | `0.1` | `0.1` | 陀螺仪协方差 |
| `mapping.det_range` | `100.0` | `50.0` | 最大检测距离 (m)，室内可缩小 |
| `mapping.extrinsic_est_en` | `false` | `false` | 是否在线估计外参 |
| `mapping.extrinsic_T` | `[-0.011, -0.02329, 0.04412]` | 按实际修改 | 雷达-IMU 平移外参 |
| `mapping.extrinsic_R` | 旋转矩阵 | 按实际修改 | 雷达-IMU 旋转外参 |

---

## 四、参数联动规则

当修改 `quatro_nano_gicp_voxel_resolution`（记为 v）时，以下参数必须联动：

```
fpfh_normal_radius = 2.5 × v  ~  3.0 × v
fpfh_radius        = 5.0 × v
noise_bound        = v/2  ~  v
save_voxel_resolution ≈ v（可略大）
```

示例：

| voxel_resolution | fpfh_normal_radius | fpfh_radius | noise_bound |
|------------------|--------------------|-------------|-------------|
| 0.3 | 0.75 ~ 0.9 | 1.5 | 0.15 ~ 0.3 |
| 0.2 | 0.5 ~ 0.6 | 1.0 | 0.1 ~ 0.2 |
| 0.15 | 0.375 ~ 0.45 | 0.75 | 0.075 ~ 0.15 |

---

## 五、场景调参速查

### 室内小场景（< 50m × 50m）

```yaml
# SAM-QN config.yaml
keyframe_threshold: 1.0
loop_detection_radius: 20.0
quatro_nano_gicp_voxel_resolution: 0.2
save_voxel_resolution: 0.2
icp_score_threshold: 1.0
distance_threshold: 20.0
fpfh_normal_radius: 0.6
fpfh_radius: 1.0
noise_bound: 0.2
```

### 室外大场景（> 100m × 100m）

```yaml
# SAM-QN config.yaml
keyframe_threshold: 2.0
loop_detection_radius: 50.0
quatro_nano_gicp_voxel_resolution: 0.4
save_voxel_resolution: 0.4
icp_score_threshold: 2.0
distance_threshold: 50.0
fpfh_normal_radius: 1.0
fpfh_radius: 2.0
noise_bound: 0.3
```

### 长走廊场景（回环困难）

```yaml
# SAM-QN config.yaml
keyframe_threshold: 0.8
loop_detection_radius: 15.0
loop_detection_timediff_threshold: 60.0   # 放宽时间约束
icp_score_threshold: 1.5                  # 略放宽匹配阈值
```

---

## 六、建图完成后

1. 建图结束，按 `Ctrl+C` 退出（析构函数会自动保存 .bag 和 .pcd）
2. 输出文件位于 `fast_lio_sam_qn/result.bag` 和 `fast_lio_sam_qn/result.pcd`
3. 将 `result.bag` 路径填入 Localization-QN 的 `basic.saved_map` 参数
4. 启动定位：`roslaunch fast_lio_localization_qn run.launch lidar:=livox`
