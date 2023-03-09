Para iniciar é necessário ter o sistema operacional Linux no seu computador, para facilitar o processo de instalação criamos alguns scripts para realizar a instalação dos pacotes e dependencias. Uma das ferramentas mais importantes que vamos usar é o ROS, precisamos primeiramente instalar o curl para executar o script que instala o ROS Noetic em sua máquina, caso ainda não tenha.

Abra o terminal usando as teclas CTRL + ALT + T e cole o comando abaixo:

```
sudo apt install curl
```
Depois de instalar o curl, execute o comando abaixo no seu terminal

```
sh -c "$(curl -fsSL https://gist.github.com/jardeldyonisio/a501a3e7fc88111c92fc63f8c465ef15/raw/install_ros_noetic.h)"
```
Caso você queira fazer a instalação manualmente pelo tutorial oficial do ROS [clique aqui](http://wiki.ros.org/noetic/Installation/Ubuntu)