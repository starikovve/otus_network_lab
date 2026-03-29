# otus_network_lab
Архитектура сетей 
Разворачиваем сетевую лабораторию

Цель: В результате выполнения ДЗ студент развернет сетевую лабораторию.

#### Дано
https://github.com/erlong15/otus-linux/tree/network
(ветка network)

Vagrantfile с начальным построением сети
- inetRouter
- centralRouter
- centralServer

тестировалось на virtualbox

#### Планируемая архитектура

построить следующую архитектуру

Сеть office1
- 192.168.2.0/26 - dev
- 192.168.2.64/26 - test servers
- 192.168.2.128/26 - managers
- 192.168.2.192/26 - office hardware

Сеть office2
- 192.168.1.0/25 - dev
- 192.168.1.128/26 - test servers
- 192.168.1.192/26 - office hardware


Сеть central
- 192.168.0.0/28 - directors
- 192.168.0.32/28 - office hardware
- 192.168.0.64/26 - wifi


Office1 ---\
-----> Central --IRouter --> internet
Office2----/

Итого должны получится следующие сервера
- inetRouter
- centralRouter
- office1Router
- office2Router
- centralServer
- office1Server
- office2Server

Теоретическая часть
- Найти свободные подсети
- Посчитать сколько узлов в каждой подсети, включая свободные
- Указать broadcast адрес для каждой подсети
- проверить нет ли ошибок при разбиении

Практическая часть
- Соединить офисы в сеть согласно схеме и настроить роутинг
- Все сервера и роутеры должны ходить в инет черз inetRouter
- Все сервера должны видеть друг друга
- у всех новых серверов отключить дефолт на нат (eth0), который вагрант поднимает для связи
- при нехватке сетевых интервейсов добавить по несколько адресов на интерфейс

Критерии оценки: 4 - сделана хотя бы часть
5 - все сделано 


# Теоретическая часть (задание)
- Найти свободные подсети
- Посчитать сколько узлов в каждой подсети, включая свободные
- Указать broadcast адрес для каждой подсети
- проверить нет ли ошибок при разбиении

**Сеть office1**
- 192.168.2.0/26 - dev 
Network:   192.168.2.0/26
Broadcast: 192.168.2.63
HostMin:   192.168.2.1
HostMax:   192.168.2.62
Hosts: 62
- 192.168.2.64/26 - test servers 
Network:   192.168.2.64/26
Broadcast: 192.168.2.127
HostMin:   192.168.2.65
HostMax:   192.168.2.126
Hosts: 62
- 192.168.2.128/26 - managers
Network:   192.168.2.128/26
Broadcast: 192.168.2.191
HostMin:   192.168.2.129
HostMax:   192.168.2.190
Hosts: 62
- 192.168.2.192/26 - office hardware
Network:   192.168.2.192/26
Broadcast: 192.168.2.255
HostMin:   192.168.2.193
HostMax:   192.168.2.254
Hosts: 62

**Сеть office2**
- 192.168.1.0/25 - dev 
Network:   192.168.1.0/25
Broadcast: 192.168.1.127
HostMin:   192.168.1.1
HostMax:   192.168.1.126
Hosts: 126
- 192.168.1.128/26 - test servers
Network:   192.168.1.128/26
Broadcast: 192.168.1.191
HostMin:   192.168.1.129
HostMax:   192.168.1.190
Hosts: 62
- 192.168.1.192/26 - office hardware 
Network:   192.168.1.192/26
Broadcast: 192.168.1.255
HostMin:   192.168.1.193
HostMax:   192.168.1.254
Hosts: 62

**Сеть central**
- 192.168.0.0/28 - directors 
Network:   192.168.0.0/28
Broadcast: 192.168.0.15
HostMin:   192.168.0.1
HostMax:   192.168.0.14
Hosts: 14       

- 192.168.0.32/28 - office hardware
Network:   192.168.0.32/28
Broadcast: 192.168.0.47
HostMin:   192.168.0.33
HostMax:   192.168.0.46
Hosts: 14 

- 192.168.0.64/26 - wifi
Network:   192.168.0.64/26
Broadcast: 192.168.0.127
HostMin:   192.168.0.65
HostMax:   192.168.0.126
Hosts: 62

**Свободные подсети**

- 192.168.0.16/28 - Свободна
- Broadcast: 192.168.0.31

- 192.168.0.48/28 - Свободна
- Broadcast: 192.168.0.63

- 192.168.0.128/25 - Свободна
- Broadcast: 192.168.0.255

- 192.168.255.64/26 
- Broadcast: 	192.168.255.127
- 
- 192.168.255.32/27
- Broadcast:  192.168.255.63
- 
- 192.168.255.16/28
- Broadcast:   	192.168.255.31
 
- 192.168.255.8/29
- Broadcast:	192.168.255.15
  
- 192.168.255.4/30
- Broadcast:	192.168.255.7

  
На этом теоретическая часть заканчивается. Можем приступать к выполнению практической части.

# Практическая часть

Изучив таблицу топологии сети и Vagrant-стенд из задания, мы можем построить полную схему сети:

<img width="2027" height="1147" alt="image" src="https://github.com/user-attachments/assets/7ebb2c52-f409-44c5-a64e-65644357aa3e" />


В данный Vagrantfile мы добавили 4 новых сервера, также к старым серверам добавили 2 интерфейса для соединения сетей офисов.

Дополнительно в коде вы видите сетевые устройства из подсети 192.168.50.0/24 — они не обязательны и потребуются, если вы планируете настраивать хосты с помощью Ansible.


После того, как все 7 серверов у нас развернуты, нам нужно настроить маршрутизацию и NAT таким образом, чтобы доступ в Интернет со всех хостов был через inetRouter и каждый сервер должен быть доступен с любого из 7 хостов. 


# Настройка NAT

Для того, чтобы на всех серверах работал интернет, на сервере inetRouter должен быть настроен NAT. В нашем Vagrantfile он настраивался с помощью команды: 
```
iptables -t nat -A POSTROUTING ! -d 192.168.0.0/16 -o eth0 -j MASQUERADE
```
При настройке NAT таким образом, правило удаляется после перезагрузки сервера. Для того, чтобы правила применялись после перезагрузки, в Ubuntu 22.04 нужно выполнить следующие действия:
1)Подключиться по SSH к хосту: vagrant ssh inetRouter
2)Проверить, что отключен другой файервол: 
```
systemctl status ufw

```

<img width="1010" height="118" alt="image" src="https://github.com/user-attachments/assets/23eada7d-dffa-4331-96a2-b966e4eaae4a" />

Если служба будет запущена, то нужно её отключить и удалить из автозагрузки:
```
systemctl stop ufw
systemctl disable ufw
```

Создаём файл /etc/iptables_rules.ipv4:


<img width="757" height="508" alt="image" src="https://github.com/user-attachments/assets/db7612a0-e454-4363-961a-be3e181e7e5d" />


Создаём файл, в который добавим скрипт автоматического восстановления правил при перезапуске системы:

<img width="653" height="152" alt="image" src="https://github.com/user-attachments/assets/9711b716-4764-4bee-86dd-55ceaa511f7e" />

Добавляем права на выполнение файла /etc/network/if-pre-up.d/iptables
```
sudo chmod +x /etc/network/if-pre-up.d/iptables
```
После перезагрузки сервера проверяем правила iptables: 
```
iptables-save
```
<img width="725" height="371" alt="image" src="https://github.com/user-attachments/assets/8bbe55f8-a194-49cd-9f17-7a1d7435617a" />

# Маршрутизация транзитных пакетов (IP forward)

Важным этапом настройки сетевой лаборатории, является маршрутизация транзитных пакетов. Если объяснить простыми словами — это возможность сервера Linux пропускать трафик через себя к другому серверу. По умолчанию эта функция отключена в Linux. Включить её можно командой: 
```
echo "net.ipv4.conf.all.forwarding = 1" >> /etc/sysctl.conf
sysctl -p
```
<img width="886" height="112" alt="image" src="https://github.com/user-attachments/assets/3a789e94-8a48-41f9-a57d-7bddd439df77" />

Посмотреть статус форвардинга можно командой: 
```
sysctl net.ipv4.ip_forward
```
Если параметр равен 1, то маршрутизация транзитных пакетов включена, если 0 — отключена. 

<img width="484" height="67" alt="image" src="https://github.com/user-attachments/assets/bcbf1441-5131-484b-9a18-e483310dc480" />

В нашей схеме необходимо включить данную маршрутизацию на всех роутерах.


<img width="774" height="151" alt="image" src="https://github.com/user-attachments/assets/867ac8a3-7c16-4307-87fe-efe2544e76a3" />


<img width="754" height="145" alt="image" src="https://github.com/user-attachments/assets/40519ee6-e568-41f0-a7f1-b16f5948033c" />


<img width="821" height="158" alt="image" src="https://github.com/user-attachments/assets/8a1e45c4-20df-40f1-b04a-6241ff59dada" />


# Отключение маршрута по умолчанию на интерфейсе eth0

При разворачивании нашего стенда Vagrant создает в каждом сервере свой интерфейс, через который у сервера появляется доступ в интернет. Отключить данный порт нельзя, так как через него Vagrant подключается к серверам. Обычно маршрут по умолчанию прописан как раз на этот интерфейс, данный маршрут нужно отключить:


Для отключения маршрута по умолчанию в файле /etc/netplan/00-installer-config.yaml добавляем отключение маршрутов, полученных через DHCP:

```
cat > /etc/netplan/00-installer-config.yaml << 'EOF'
# This is the network config written by 'subiquity'
network:
  ethernets:
    eth0:
      dhcp4: true
      dhcp4-overrides:
          use-routes: false
      dhcp6: false
  version: 2
EOF
```

```
netplan try
```

Отключение дефолтного маршрута требуется настроить на всех хостах кроме inetRouter

<img width="761" height="140" alt="image" src="https://github.com/user-attachments/assets/7237de61-3d92-4cbf-bf92-f61a7c346f35" />

# Настройка статических маршрутов

Для настройки статических маршрутов используется команда ip route. 

Давайте рассмотрим пример настройки статического маршрута на сервере office1Server.
Исходя из схемы мы видим, что трафик с данного сервера будет идти через office1Router. 
Office1Server и office1Router у нас соединены через сеть managers (192.168.2.128/26).

В статическом маршруте нужно указывать адрес следующего хоста.
Таким образом мы должны указать на сервере office1Server маршрут, в котором доступ к любым IP-адресам у нас будет происходить через адрес 192.168.2.129, который расположен на сетевом интерфейсе office1Router.

Команда будет выглядеть так: 
```
ip route add 0.0.0.0/0 via 192.168.2.129 
```

<img width="770" height="410" alt="image" src="https://github.com/user-attachments/assets/deb37373-8adc-4ee3-8104-507794bd6b6d" />

Удалить маршрут: 
```
ip route del 0.0.0.0/0 via 192.168.2.129 
```

# Важно помнить, что маршруты, настроенные через команду ip route удаляются после перезагрузки или перезапуске сетевой службы. 

Для того, чтобы маршруты сохранялись после перезагрузки нужно их указывать непосредственно в файле конфигурации сетевых интерфейсов:

В современных версиях Ubuntu, для указания маршрута нужно поправить netplan-конфиг. Конфиги netplan хранятся в виде YAML-файлов и обычно лежат в каталоге /etc/netplan

<img width="597" height="69" alt="image" src="https://github.com/user-attachments/assets/745f1a3b-9a80-4a2f-9fc8-b9c2b020cb94" />


В нашем стенде такой файл - /etc/netplan/50-vagrant.yaml 

Для добавления маршрута, после раздела addresses нужно добавить блок:
routes:
      - to: <сеть назначения>/<маска>
   via: <Next hop address>

<img width="391" height="409" alt="image" src="https://github.com/user-attachments/assets/96d700c7-6c6e-457c-8239-f03b1f8c0c17" />

В YAML-файле очень важно следить за правильными отступами, ошибка в один пробел не даст сохранить изменения.

Применение изменений:
```
netplan try
```


При настройке интерфейсов и маршрутов в любой из ОС можно оставлять комментарии в файле. Перед комментарием должен стоять знак «#»

Настройте самостоятельно все маршруты на серверах. Важно помнить, что помимо маршрутов по умолчанию, вам нужно будет использовать обратные маршруты.

Давайте разберем пример такого маршрута: допустим мы хотим отправить команду ping с сервера office1Server (192.168.2.130) до сервера centralRouter (192.168.0.1) 
Наш трафик пойдёт следующим образом: office1Server — office1Router — centralRouter — office1Router — office1Server


Указываю обратные маршруты на центральном роутере к сетям о которых он не знает, это будут сети за 

office1Router
office2Router
```
centralRouter:~#
ip route add 0.0.0.0/0 via 192.168.255.1   маршрут по умолчанию через inetRouter
ip route add 192.168.2.0/24 via 192.168.255.10  за ним наши сети : делаем маску больше для уменьшения нагрузки и кода
192.168.2.0/26
192.168.2.64/28
192.168.2.192/26
192.168.2.128/26

ip route add 192.168.1.0/24 via 192.168.255.6 эти сети за office2Router
```
inetRouter:~# указываем обратный маршрут на всю подсеть
```
ip route add 192.168.0.0/16 via 192.168.255.2
```

на office1Router указываем подсеть за office2Router 
```
ip route add 0.0.0.0/0 via 192.168.255.9
ip route add 192.168.1.0/24 via 192.168.255.9
ip route add 192.168.0.0/25 via 192.168.255.9
```
на office2Router указываем подсеть за office1Router 
```
ip route add 0.0.0.0/0 via 192.168.255.5
ip route add 192.168.2.0/24 via 192.168.255.5
ip route add 192.168.0.0/25 via 192.168.255.5
```
Проверяем доступ между серверами , нам достаточно с одного центрального пустить пинг на остальные два

<img width="907" height="652" alt="image" src="https://github.com/user-attachments/assets/7a4351ab-c3c0-4b97-997d-0e8c6740ca50" />

<img width="717" height="104" alt="image" src="https://github.com/user-attachments/assets/8a7f1a3f-621d-4f46-9adf-57d2d9bd3f77" />

# Практическая часть закончена
