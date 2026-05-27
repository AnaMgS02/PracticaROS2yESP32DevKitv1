FASE 1 — Crear la VM de Ubuntu 20.04
Paso 1 — Descargar Ubuntu 20.04
Descarga el ISO desde:
https://releases.ubuntu.com/20.04/ubuntu-20.04.6-desktop-amd64.iso
Paso 2 — Crear la VM en VirtualBox
Abre VirtualBox y haz clic en Nueva, luego configura:

Nombre: ubuntu-ros2
Tipo: Linux
Versión: Ubuntu (64-bit)
RAM: mínimo 4096 MB (4GB), recomendado 8GB
Disco duro: 40 GB mínimo

Paso 3 — Configurar red en modo Bridge (CRÍTICO)
Antes de arrancar la VM:

Selecciona la VM → Configuración → Red
Adaptador 1: cambia NAT por Adaptador puente
En "Nombre" selecciona tu adaptador WiFi (el que tiene la conexión al hotspot)

Paso 4 — Arrancar e instalar Ubuntu
Asigna el ISO descargado como disco óptico y arranca. Instala Ubuntu normalmente con configuración por defecto.

FASE 2 — Configurar Ubuntu en la VM
Una vez instalado Ubuntu, abre una terminal y corre todo esto:
bash# Verificar IP (debe ser 192.168.43.xxx)
ip addr show | grep "inet " | grep -v 127

# Actualizar sistema
sudo apt update && sudo apt upgrade -y

# Instalar dependencias base
sudo apt install -y curl gnupg2 lsb-release git python3-pip

FASE 3 — Instalar ROS2 Foxy
bash# Agregar repositorio ROS2
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key \
  -o /usr/share/keyrings/ros-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] \
  http://packages.ros.org/ros2/ubuntu $(lsb_release -cs) main" | \
  sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

sudo apt update
sudo apt install -y ros-foxy-desktop

# Agregar al bashrc para no tener que hacer source cada vez
echo "source /opt/ros/foxy/setup.bash" >> ~/.bashrc
source ~/.bashrc

# Instalar rosdep
sudo apt install -y python3-rosdep
sudo rosdep init
rosdep update

FASE 4 — Instalar micro-ROS
bash# Crear workspace
mkdir ~/microros_ws
cd ~/microros_ws

# Clonar micro-ROS setup
git clone -b foxy https://github.com/micro-ROS/micro_ros_setup.git src/micro_ros_setup

# Instalar dependencias
sudo apt update && rosdep update
rosdep install --from-path src --ignore-src -y

# CRÍTICO — versión correcta de empy
pip3 install empy==3.3.4 --user

# Compilar
colcon build
source install/local_setup.bash

FASE 5 — Compilar el agente micro-ROS
bashros2 run micro_ros_setup create_agent_ws.sh
pip3 install empy==3.3.4 --user
ros2 run micro_ros_setup build_agent.sh
source install/local_setup.bash

FASE 6 — Compilar el firmware del ESP32
bash# Crear firmware workspace
ros2 run micro_ros_setup create_firmware_ws.sh freertos esp32

# CRÍTICO — degradar empy en entorno ESP-IDF
source ~/microros_ws/firmware/toolchain/espressif/python_env/idf4.1_py3.8_env/bin/activate
pip install empy==3.3.4
deactivate

# Clonar el repositorio del robot
git clone https://github.com/Reinbert/ros_esp32cam_diffdrive \
  firmware/freertos_apps/apps/ros_esp32cam_diffdrive

# Ver tu IP en la VM
ip addr show | grep "inet " | grep -v 127
# Anota la IP, ejemplo: 192.168.43.XXX

# Configurar con tu IP
ros2 run micro_ros_setup configure_firmware.sh ros_esp32cam_diffdrive \
  -t udp -i [TU_IP_VM] -p 8888

# Configurar WiFi
ros2 run micro_ros_setup build_firmware.sh menuconfig
# → micro-ROS Transport Settings → WiFi Configuration
# → Ingresa SSID y contraseña del hotspot → Guarda y sal

# Compilar
ros2 run micro_ros_setup build_firmware.sh
Si falla por tinydir, descarga manualmente como hicimos antes y repite.

FASE 7 — Flashear el ESP32
Conecta el ESP32 por USB a Windows. Necesitas pasarlo a la VM:
En VirtualBox con la VM corriendo:

Dispositivos → USB → selecciona el ESP32 (Silicon Labs CP210x)

En Ubuntu dentro de la VM:
bash# Verificar que aparece
ls /dev/ttyUSB*

# Dar permisos
sudo adduser $USER dialout
sudo chmod 666 /dev/ttyUSB0

# Flashear
cd ~/microros_ws/firmware/freertos_apps/microros_esp32_extensions/build

python3 ~/microros_ws/firmware/toolchain/esp-idf/components/esptool_py/esptool/esptool.py \
  --chip esp32 --port /dev/ttyUSB0 --baud 460800 \
  write_flash --flash_mode dio --flash_freq 40m --flash_size 2MB \
  0x1000  bootloader/bootloader.bin \
  0x8000  partition_table/partition-table.bin \
  0x10000 ros_esp32cam_diffdrive.bin

FASE 8 — Probar la conexión
Terminal 1 — Agente:
bashsource /opt/ros/foxy/setup.bash
source ~/microros_ws/install/local_setup.bash
ros2 run micro_ros_agent micro_ros_agent udp4 --port 8888
Resetea el ESP32 con EN. Debes ver:
[info] create_client
[info] create_session
Terminal 2 — Verificar tópico:
bashsource /opt/ros/foxy/setup.bash
ros2 topic list
# Debe aparecer /cmd_vel
Terminal 3 — Control por teclado:
bashsudo apt install -y ros-foxy-teleop-twist-keyboard
source /opt/ros/foxy/setup.bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard

FASE 9 — Control por texto (tu objetivo final)
Una vez que todo funcione, agrega este script en la VM:
python# text_teleop.py
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist

class TextTeleop(Node):
    def __init__(self):
        super().__init__('text_teleop')
        self.pub = self.create_publisher(Twist, '/cmd_vel', 10)

    def send(self, linear, angular):
        msg = Twist()
        msg.linear.x = float(linear)
        msg.angular.z = float(angular)
        self.pub.publish(msg)

def main():
    rclpy.init()
    node = TextTeleop()
    comandos = {
        'adelante':  (0.5,  0.0),
        'atras':     (-0.5, 0.0),
        'izquierda': (0.0,  0.5),
        'derecha':   (0.0, -0.5),
        'stop':      (0.0,  0.0),
    }
    print("Comandos: adelante, atras, izquierda, derecha, stop")
    while rclpy.ok():
        cmd = input(">> ").strip().lower()
        if cmd in comandos:
            node.send(*comandos[cmd])
        else:
            print(f"Comando no reconocido. Usa: {list(comandos.keys())}")
    rclpy.shutdown()

if __name__ == '__main__':
    main()
bashsource /opt/ros/foxy/setup.bash
python3 text_teleop.py
