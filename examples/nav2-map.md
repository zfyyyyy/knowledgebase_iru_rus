# 为什么刚保存了地图，Nav2 还在用原来的那张？

在 Robot Programming 的 `d51870b` 版本中，导航启动文件默认选择 `race_map.yaml`。单独保存一份 `keyboard_map.yaml` 不会改变这个默认值。

## 背景

[键盘建图演示](https://github.com/p20030920p/Robot-Programming/blob/d51870be35852dcff3cf6464c421ac2e971f0902/README.zh-CN.md#slam-建图)展示了怎样保存地图。复现导航演示时，怎样判断它是否用了刚才保存的文件？

## 原理与原因

先查导航入口读取了哪个 YAML，再查 YAML 的 `image` 字段。这样就能把加载的地图和对应的图像配起来。

| 用途 | 地图配置 | 配置指向的图像 |
| --- | --- | --- |
| 键盘建图演示的产物 | [keyboard_map.yaml](https://github.com/p20030920p/Robot-Programming/blob/d51870be35852dcff3cf6464c421ac2e971f0902/slam/race_slam/maps/keyboard_map.yaml) | `keyboard_map.pgm` |
| 导航的默认输入 | [race_map.yaml](https://github.com/p20030920p/Robot-Programming/blob/d51870be35852dcff3cf6464c421ac2e971f0902/slam/race_slam/maps/race_map.yaml) | `race_map.pgm` |

## 最小验证

在上述版本的 **Robot Programming 源码根目录** 打开 Bash。这里只读文件，无需启动 ROS。

```bash
grep -nE 'map_file|race_map\.yaml' nav2/race_navigation/launch/localization_navigation.launch.py
grep -H '^image:' slam/race_slam/maps/{keyboard_map,race_map}.yaml
```

第一条命令找出三行代码。启动文件第 18 行读取 `map` 参数，第 51 行将它传给定位模块，第 97 行把默认文件设为 `race_map.yaml`。第二条命令输出的两个 `image` 字段应与上表一致。

## 处理与复查

如果要用自己保存的地图，先检查 YAML 和图像都能读取，再启动导航。假设地图保存在主目录，下面的命令适用于已构建并加载该项目工作区的终端。切换前先退出原来的仿真和建图进程。

```bash
ros2 launch race_navigation localization_navigation.launch.py map:="$HOME/keyboard_map.yaml"
```

在地图服务器的启动日志中核对加载路径，再在 RViz 中对照新地图上的特征，例如一段新走廊的位置。

**验证范围**　已检查源文件和两份 YAML，并运行上面的两条 `grep` 命令。指定地图后的仿真效果待验证。

## 参考资料

- [导航启动文件](https://github.com/p20030920p/Robot-Programming/blob/d51870be35852dcff3cf6464c421ac2e971f0902/nav2/race_navigation/launch/localization_navigation.launch.py#L95-L98)定义了地图默认值。[定位模块](https://github.com/p20030920p/Robot-Programming/blob/d51870be35852dcff3cf6464c421ac2e971f0902/nav2/race_navigation/launch/localization_navigation.launch.py#L46-L56)接收这个参数。
