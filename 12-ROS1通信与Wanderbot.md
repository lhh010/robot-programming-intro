# 12 — ROS1通信与Wanderbot

> **核心问题**　节点如何发现彼此，长任务如何反馈或中断？

- [1. 节点与坐标变换](#1-节点与坐标变换)
- [2. 话题收发与锁存](#2-话题收发与锁存)
- [3. 服务定义与调用](#3-服务定义与调用)
- [4. 动作与抢占](#4-动作与抢占)
- [5. Wanderbot 开环控制](#5-wanderbot-开环控制)
- [常见考点](#常见考点)
- [关键词索引](#关键词索引)
- [返回总目录](00-总目录与索引.md)

---

## 1. 节点与坐标变换

> 预备知识 1–13 页

ROS 1 的节点是运行中的进程，包组织程序、接口、资源和依赖，工作空间统一编译多个包。roscore 启动 Master、参数服务器和日志相关服务。rosrun 启动一个可执行程序，roslaunch 可集中配置多个节点、参数与重映射。

Catkin 的 src 存源文件，build 存中间结果，devel 提供开发环境。catkin_make 后加载 source devel/setup.bash。ROS 2 实验改用 colcon build 和 source install/setup.bash，不需要启动 roscore。

TF 维护带时间的坐标系树。map 提供全局参考，odom 提供短时连续运动，base_link 固连车身，传感器外参给出其相对车身的位置与朝向。

**机器人向前走后，固定墙面为何在激光坐标系里移动？**

传感器随底盘移动。按扫描时刻把观测从 laser 经 base_link、odom 变换到 map，才能在固定地图上对齐。使用错误时刻的变换会让墙面出现重影。

## 2. 话题收发与锁存

> 预备知识 14–26 页

发布端 init_node → Publisher 指定名称、消息类型和队列 → 循环 publish → Rate.sleep。订阅端 Subscriber 注册回调，spin 保持节点运行，回调从消息字段取值。

先用 rostopic list 查名称，info 查端点和类型，echo 看实际值，hz 看频率。队列限制积压量，锁存决定晚到订阅者能否获取最后一次发布，两者解决不同问题。

**地图只在启动时发布一次，后来打开 RViz 为什么看不到？**

普通话题不补发历史消息。ROS 1 中仍存活的锁存发布者会向新订阅者发送最后一条。ROS 2 需检查发布和订阅的 transient_local 持久性与历史设置。

## 3. 服务定义与调用

> 预备知识 27–41 页

.srv 中请求与响应由单行 --- 分隔。package.xml 声明 message_generation 与 message_runtime 等依赖，CMakeLists.txt 注册 add_service_files 和 generate_messages，重新构建后生成服务类型及 Request、Response。

服务端通过 rospy.Service 注册回调并返回响应。客户端 wait_for_service 等待可用，创建 rospy.ServiceProxy 后传入参数。可用 rosservice list、rosservice type、rossrv show、rosservice call 分层排查。

**WordCount 服务能发现却无法调用，先查什么？**

核对服务名和两端生成的接口类型，确认重新编译后两个终端都加载了工作空间。请求是 string words，响应是 uint32 count，不能直接交换字段顺序。

## 4. 动作与抢占

> 动作课 1–25 页

Timer.action 按 Goal、Result、Feedback 顺序定义。目标 time_to_wait，结果 time_elapsed 和 updates_sent，反馈 time_elapsed 和 time_remaining。使用 actionlib_msgs、add_action_files 和 generate_messages 生成接口。

SimpleActionClient 等待服务器、send_goal、接收反馈、等待或取消、读取状态与结果。SimpleActionServer 循环检查 is_preempt_requested，分段休眠并 publish_feedback。一次阻塞睡完整个计时周期会推迟响应取消请求。

**计时任务被取消、超时参数非法、正常到点分别怎样结束？**

示例中客户端取消或新目标触发抢占，服务端检查后 set_preempted。请求超过 60 秒时 set_aborted。正常完成调用 set_succeeded。三种情况都应结束当前回调，避免重复设置终态。

## 5. Wanderbot 开环控制

> 动作课 26–33 页

Gazebo 仿真 TurtleBot。红灯 Twist 所有分量为零，绿灯令 linear.x=0.5。循环比较当前 ROS 时间与下次切换时间，到点翻转 driving_forward 并重设下一时刻，按固定频率持续发布。

课件用 ROS 1 的速度复用器输入，实验常见 /cmd_vel。此处按时间切换，专题 09 的避障版根据 /scan 切换状态，循线版按图像误差连续调转向。

**10 Hz 发布速度、每 3 秒切换红绿灯，绿灯直行多远？**

忽略加减速，0.5 m/s 持续 3 s 走 1.5 m，大约发布 30 次。发布周期 0.1 s，切换周期 3 s。若车轮打滑，程序仍按时间切换。

## 常见考点

- [§1 机器人向前走后，固定墙面为何在激光坐标系里移动？](#1-节点与坐标变换) 传感器随底盘移动。
- [§2 地图只在启动时发布一次，后来打开 RViz 为什么看不到？](#2-话题收发与锁存) 普通话题不补发历史消息。
- [§3 WordCount 服务能发现却无法调用，先查什么？](#3-服务定义与调用) 核对服务名和两端生成的接口类型，确认重新编译后两个终端都加载了工作空间。
- [§4 计时任务被取消、超时参数非法、正常到点分别怎样结束？](#4-动作与抢占) 示例中客户端取消或新目标触发抢占，服务端检查后 set_preempted。
- [§5 10 Hz 发布速度、每 3 秒切换红绿灯，绿灯直行多远？](#5-wanderbot-开环控制) 忽略加减速，0.5 m/s 持续 3 s 走 1.5 m，大约发布 30 次。

## 关键词索引

`节点与坐标变换` `坐标变换` `TF` `话题收发与锁存` `锁存` `Latch` `服务定义与调用` `服务代理` `ServiceProxy` `动作与抢占` `抢占` `Preemption` `Wanderbot 开环控制` `速度指令` `Twist`

[返回总目录](00-总目录与索引.md)
