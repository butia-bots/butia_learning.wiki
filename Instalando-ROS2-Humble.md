# Setup Inicial para instalar o ROS2 Humble
_*Aviso: Esse tutorial é pensado usando o Ubuntu Linux 22.04_

Inicialmente garanta que o sistema possui:
```
sudo apt install software-properties-common
sudo add-apt-repository universe
```

Então, adicione o GPG do ROS2:
```
sudo apt update && sudo apt install curl -y
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
```

Junto a isso adicione o repositório instalado na lista de sources:
```
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
```

# Instalando os pacotes para ROS2 Humble

Atualize o sistema antes de prosseguir usando:
```
sudo apt update
sudo apt upgrade
```

Então, instale o pacote do ROS2 Humble:
```
sudo apt install ros-humble-desktop
```

Tipicamente, sempre é preciso usar a source ao abrir um terminal para usar ROS:
```
source /opt/ros/humble/setup.bash
```

_*A fim de poupar tempo, é possível automatizar esse processo para toda vez que você abrir uma nova shell, assim:_
```
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

### Testando 

Para testar se a API está funcionando corretamente, execute o exemplo do C++ talker em um terminal:
```
ros2 run demo_nodes_cpp talker
```

E, em outra janela, rode o exemplo do Python listener:
```
ros2 run demo_nodes_py listener
```

Com tudo funcionando, o comportamento esperado é:

![image](https://github.com/user-attachments/assets/ffccf1b2-c343-472a-bc6a-4048223fe9e3)
![image](https://github.com/user-attachments/assets/44e57d90-ffa6-42c0-a45c-6a8b8fe1af37)


# Criando um workspace
_*Primeiramente, tenha certeza de que o ambiente foi inicializado usando o comando do source antes de começar_

Crie um diretório fbot_ws (para indicar que esse é o workspace do fbot) e um src na qual ficarão os repositórios usados:
```
mkdir -p ~fbot_ws/src
cd ~/fbot_ws/src
```

Clone os repositórios desejados dentro do diretório `/fbot_ws/src`:
```
git clone https://github.com/butia-bots/fbot_description.git
git clone https://github.com/butia-bots/fbot_navigation.git
```
_*Outros repositórios da equipe podem ser achados clicando [aqui](https://github.com/orgs/butia-bots/repositories)_

Para o caso de repositórios privados (como o fbot_behavior) faça o mesmo, mas será necessário usar seu usuário no github e o uso de um personal access token (ou uma chave SSH) como senha.
```
git clone https://github.com/butia-bots/fbot_behavior.git
```
_*Para mais informação de como criar um personal access token, clique [aqui](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-personal-access-token-classic)_

A autorização será parecida com:

![image](https://github.com/user-attachments/assets/6f362197-411a-440e-acc1-b28cfeccc89c)

Onde, YOUR_USERNAME deve ser seu email participante da organização e o campo de senha deve ser preenchido com o personal access token

Volte ao repositório root `/fbot_ws` para prosseguir:
```
cd ..
```

Depois disso, inicialize o rosdep:
```
sudo rosdep init
rosdep update
```

Então, resolva as dependências dos repositórios em `/fbot_ws`:
```
rosdep install -i --from-path src --rosdistro humble -y
```

Faça a build do workspace:
```
colcon build
```

Em um novo terminal, faça:
```
source /opt/ros/humble/setup.bash
```

Então, vá para o root do diretório
```
cd ~/fbot_ws
```
E crie um source de overlay local
```
source install/local_setup.bash
```

Para entender melhor o funcionamento dos diferentes tipos de source (overlay/underlay) clique [aqui](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Creating-A-Workspace/Creating-A-Workspace.html#source-the-overlay)


# Mais informações
Caso seja necessário mais informações é possível consultar a documentação do ros em:

[Instalação](https://docs.ros.org/en/humble/Installation.html)

[Criando um Workspace](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Creating-A-Workspace/Creating-A-Workspace.html)