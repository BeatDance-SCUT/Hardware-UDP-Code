# BeatDance：ESP32-S3 IMU 六轴数据 UDP 实时传输与可视化

## 适用硬件与接线
- ESP32-S3 Super Mini，I²C SDA=GPIO8，SCL=GPIO9。
- GY-9250 模块：实际 WHO_AM_I=0x70，按 MPU6500 六轴使用（也兼容 WHO_AM_I=0x71 的 MPU9250 六轴）。
- IMU VCC→3V3，GND→GND，SDA→GPIO8，SCL→GPIO9。
- **不发送磁力计数据**。当前硬件磁力计 0x0C 未响应。

## 最快运行步骤（Windows）
1. 电脑连接与 ESP32 相同的可相互访问的 Wi-Fi（ESP32 仅支持 2.4 GHz）。不要使用开启客户端隔离的访客网络。
2. 打开 `BeatDance_IMU_UDP/BeatDance_IMU_UDP.ino`，根据网络设置 `WIFI_SSID`、`WIFI_PASSWORD`。下位机会自动发现接收端的 IP 与数据端口，采样目标频率为 50 Hz。
3. 在 Arduino IDE 选择 ESP32-S3 开发板及串口，上传 `.ino`。串口监视器波特率为 115200。
4. 配置 Python 环境（需先安装 [uv](https://docs.astral.sh/uv/)）。在项目根目录运行 `uv sync`，uv 会依据 `.python-version` 准备 Python 3.11，并按 `uv.lock` 安装依赖。
5. 运行 `uv run imu_udp_plot.py`。也可启动软件仓库的采集工作台并点击“开始采集”。同一台电脑使用一个接收程序即可。
6. 使用 `uv run imu_udp_plot.py --port 5500 --csv recording.csv` 可更改数据端口并记录 CSV。下位机会从发现回复获取这个端口。

> [!IMPORTANT]
> 当前Wi-Fi地址**硬编码**为:
> SSID:`BeatDance-SCUT`
> PASSWORD:`test1234`
> 请使用2.4GHz热点为下位机创造通讯环境。

## UDP 传输接口 v1
- **传输**：UDP over IPv4，局域网明文。ESP32 单播发送 IMU 数据，接收程序应答发现和探测请求。
- **发现**：ESP32 每 2 秒向子网广播地址的 UDP `5006` 发送 ASCII `BEATDANCE_DISCOVER_V1 <nonce>`，其中 `<nonce>` 是 8 位小写十六进制数。接收程序从数据套接字单播回复 `BEATDANCE_RECEIVER_V1 <nonce>`。两种消息均无换行符。ESP32 将首个有效回复的源 IP 和源端口用作目的端。
- **数据端口**：PC 默认在 `0.0.0.0:5005` 接收，也可用 `--port` 指定其他数据端口。保持默认监听地址可接收局域网广播。
- **消息边界**：每一个 UDP 数据报即一条 JSON 消息，UTF-8，不需换行符，不应假定能可靠送达或严格按序。
- **目标发送率**：50 Hz（20 ms/帧），Wi-Fi 拥塞、I²C 错误等会造成抖动或丢包。
- **内容**：当前仅六轴（加速度与角速度），附带 IMU 温度；不含地磁、姿态角或四元数。

示例：

```json
{"v":1,"device":"esp32s3-imu-01","seq":132,"t_ms":5489,"imu_id":"0x70","acc_g":[0.012,-0.008,1.001],"gyro_dps":[1.25,-0.50,0.15],"temp_c":28.5}
```

| 字段 | 类型 | 含义 | 单位/备注 |
| --- | --- | --- | --- |
| `v` | int | 数据协议版本 | 当前固定 1 |
| `device` | string | 设备标识 | 当前 `esp32s3-imu-01` |
| `seq` | uint32 | 每次成功读取 IMU 的样本序号 | 从 0 递增；断网时亦递增；用于检测序号缺口；重启后重置 |
| `t_ms` | uint32 | ESP32 毫秒时钟 | `millis()`，自开机以来，不是 Unix 时间戳；约 49.7 天回绕 |
| `imu_id` | string | `WHO_AM_I` | `0x70` 为 MPU6500，`0x71` 为 MPU9250 |
| `acc_g` | float[3] | 加速度 X、Y、Z | g，1g≈9.80665 m/s²；静止时模长≈1g，未消除重力 |
| `gyro_dps` | float[3] | 角速度 X、Y、Z | °/s，未做静态零偏校准 |
| `temp_c` | float | IMU 芯片温度估算 | °C，并非室温 |

### 量程、精度和坐标
- 加速度量程 ±4g；原始数据除以 8192 转换为 g。
- 角速度量程 ±500°/s；原始数据除以 65.5 转换为 °/s。
- 配置约 20 Hz 数字低通滤波；寄存器目标输出频率 50 Hz。
- X/Y/Z 轴是 **IMU 芯片自身的坐标系**，不是电脑屏幕/房间的世界坐标系；方向要参考实际模块丝印/安装方式。
- 示例没有进行陀螺仪零偏、加速度偏移/尺度校准，也没有计算姿态角。

### 接口行为
- ESP32 每 2 秒向当前数据端点单播探测，连续 6 秒未获回复会恢复广播发现。IMU 样本不重传。
- `seq` 缺口表示接收端观察到遗漏的样本序号，可能由 UDP 丢包、读取失败或设备重连造成，并不必然等于纯网络丢包。
- 两设备应放在可信的本地网络；UDP 消息无鉴权，不建议直接在公网暴露接收端口。
- Python 可通过 `--csv` 保存每个收到的样本，增加电脑接收时间 `pc_time` 便于离线分析。
- 多个 ESP32 选择同一个绘图程序时，样本会显示在同一张图里。

## 故障排查
- `IMU initialization failed`：检查 I²C 连接、电源、地址及 NCS。
- `Wi-Fi: disconnected`：检查 Wi-Fi SSID/密码和 2.4 GHz 网络支持。
- Python 一直显示 `WAITING FOR UDP`：检查串口是否出现 `Sending UDP to`，确认 Wi-Fi 支持局域网广播和设备互通，并在 Windows 防火墙中允许 Python 接收 UDP `5006` 和数据端口。
- 已有数据但数值不变：检查 IMU 是否实际运动；串口查看 `read errors`；检查供电和 I²C。
- 曲线不平滑或丢序号：检查 Wi-Fi 信号及设备负载，必要时降低发送频率。
