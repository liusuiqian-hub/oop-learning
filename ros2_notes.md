mkdir -p ~/ros2_ws/src    #这个是创建目录
cd ~/ros2_ws/src          #这个是进入目录
ros2 pkg create --build-type ament_cmake mytask1_interfaces
"ros2 pkg create"是用来创建一个ROS2功能包
"build-type ament_cmake"是指定用CMake来编译
"mytask1_interfaces"我们创建的包名,执行后,它会自行生成:
1.package.xml (记录包的信息和依赖)
2.CmakeLists.txt(告诉Cmake怎么编译)
3.一些基础目录和文件
ros2_ws/src/mytask1_interfaces
msg
cd ~/ros2_ws/src/mytask1_interfaces
touch msg/TwoNum.msg
gedit msg/TwoNum.msg
int32 num1
int32 num2
或
touch ~/ros2_ws/src/mytask1_interfaces/msg/TwoNum.msg
#"touch"创建一个空的文件.
#"~/ros2_ws/src/mytask1_interfaces/msg/"文件所在的文件夹
#"TwoNum.msg"文件名,也是ROS2的自定义消息文件
gedit ~/ros2_ws/src/mytask1_interfaces/msg/TwoNum.msg

gedit ~/ros2_ws/src/mytask1_interfaces/CMakeLists.txt
在 endif() 和 ament_package() 之间加入：

find_package(rosidl_default_generators REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/TwoNum.msg"
)
gedit ~/ros2_ws/src/mytask1_interfaces/package.xml
在 /package上方加入
<buildtool_depend>rosidl_default_generators</buildtool_depend>
<exec_depend>rosidl_default_runtime</exec_depend>
<member_of_group>rosidl_interface_packages</member_of_group>
cd ~/ros2_ws
colcon build --packages-select mytask1_interfaces
Starting >>> mytask1_interfaces
Finished <<< mytask1_interfaces [7.59s]

Summary: 1 package finished [7.82s]
source install/setup.bash
ros2 interface show mytask1_interfaces/msg/TwoNum
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_python task1_pubsub --dependencies rclpy mytask1_interfaces
touch ~/ros2_ws/src/task1_pubsub/task1_pubsub/publisher_node.py
gedit ~/ros2_ws/src/task1_pubsub/task1_pubsub/publisher_node.py
import rclpy
from rclpy.node import Node
from mytask1_interfaces.msg import TwoNum

class NumPublisher(Node):
    def __init__(self):
        super().__init__("two_num_publisher")
        self.pub = self.create_publisher(TwoNum, "/two_number", 10)
        self.timer_period = 1.0
        self.timer = self.create_timer(self.timer_period, self.timer_callback)
        self.count = 0

    def timer_callback(self):
        msg = TwoNum()
        msg.num1 = self.count
        msg.num2 = self.count * 2
        self.pub.publish(msg)
        self.get_logger().info(f"发布 num1={msg.num1}, num2={msg.num2}")
        self.count += 1

def main(args=None):
    rclpy.init(args=args)
    node = NumPublisher()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == "__main__":
    main()

touch ~/ros2_ws/src/task1_pubsub/task1_pubsub/subscriber_node.py
gedit ~/ros2_ws/src/task1_pubsub/task1_pubsub/subscriber_node.py
import rclpy
from rclpy.node import Node
from mytask1_interfaces.msg import TwoNum

class NumSubscriber(Node):
    def __init__(self):
        super().__init__("two_num_subscriber")
        self.sub = self.create_subscription(
            TwoNum,
            "/two_number",
            self.topic_callback,
            10
        )

    def topic_callback(self, msg):
        result = msg.num1 + msg.num2
        self.get_logger().info(
            f"收到 num1={msg.num1}, num2={msg.num2}, 相加结果={result}"
        )

def main(args=None):
    rclpy.init(args=args)
    node = NumSubscriber()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == "__main__":
    main()
gedit ~/ros2_ws/src/task1_pubsub/setup.py
entry_points={
    'console_scripts': [
        'pub_node = task1_pubsub.publisher_node:main',
        'sub_node = task1_pubsub.subscriber_node:main',
    ],
},
colcon build --symlink-install --packages-select task1_pubsub
source install/setup.bash
ros2 run task1_pubsub pub_node
cd ~/ros2_ws
source install/setup.bash
ros2 run task1_pubsub sub_node
