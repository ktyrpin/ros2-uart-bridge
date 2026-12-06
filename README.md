# ROS 2 UART Bridge

A Python node that reads drill temperature frames over UART and publishes the latest valid reading to ROS 2 at 1 Hz while the sensor is sending valid data. The serial port is passed as a command-line argument. The bridge accepts newline-terminated frames such as `TEMP:34.2` and logs a warning when it discards an invalid frame such as `TEMP:ERR_CRC_FAIL`.

| ROS 2 interface | Value |
| --- | --- |
| Node | `drill_sensor_bridge` |
| Topic | `/rover/drill/temperature` |
| Message type | `std_msgs/msg/Float32` |

## Run the Docker demo

The demo uses ROS 2 Jazzy and a simulated sensor. Run the simulator and bridge in the same container so they can access the same virtual serial port.

**Terminal 1 · Build the image and start the simulator**

From the folder containing the Dockerfile, run the following commands on the host.

```bash
docker build -t ros2-uart-bridge .
docker run --rm -it --name ros2-uart-demo -v "$PWD:/workspace" -w /workspace ros2-uart-bridge bash
```

Inside the container, start the simulator and note the port path it prints.

```bash
python3 sensor_mock_basic.py
```

**Terminal 2 · Run the bridge**

```bash
docker exec -it ros2-uart-demo bash
cd /workspace
source /opt/ros/jazzy/setup.bash
python3 serial_bridge_node.py /dev/pts/1
```

Replace `/dev/pts/1` with the path printed by the simulator.

**Terminal 3 · Check the output**

```bash
docker exec -it ros2-uart-demo bash
source /opt/ros/jazzy/setup.bash
ros2 topic echo /rover/drill/temperature
```

Press Ctrl+C to stop `echo`, then check the publication rate.

```bash
ros2 topic hz /rover/drill/temperature
```

With valid readings arriving continuously, the reported rate should be close to 1 Hz.

## Credits

This bridge was developed for the Level 2 recruitment task by [KN CybAiR](https://github.com/CybAiR/recruitment-tasks). The sensor simulator and Dockerfile come from the original task. See [LICENSE](LICENSE) for the original MIT notice.
