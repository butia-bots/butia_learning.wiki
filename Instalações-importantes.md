## ROS (Robot Operating System)

Para começar, é necessário ter o sistema operacional Linux instalado em seu computador. Para facilitar o processo de instalação, criamos alguns scripts que ajudam a instalar os pacotes e dependências necessárias. Uma das ferramentas mais importantes que usaremos é o ROS. Para instalá-lo, primeiro você precisa instalar o curl, que é usado para executar o script de instalação do ROS Noetic em sua máquina, caso ainda não tenha instalado. Para fazer isso, abra o terminal usando as teclas CTRL + ALT + T e cole o seguinte comando:

```
sudo apt install curl
```
Depois de instalar o curl, execute o comando abaixo no seu terminal

```
sh -c "$(curl -fsSL https://gist.github.com/jardeldyonisio/a501a3e7fc88111c92fc63f8c465ef15/raw/install_ros_noetic.h)"
```
Caso você queira fazer a instalação manualmente pelo tutorial oficial do ROS [clique aqui](http://wiki.ros.org/noetic/Installation/Ubuntu).