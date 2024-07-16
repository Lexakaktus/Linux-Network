## Part 1. Инструмент ipcalc

#### 1.1  Сети и маски  
  1.  ipcalc 192.167.38.54/13
  ![Alt text](images/1.0.png)
  2. Перевод маски
   * 255.255.255.0  в префиксной: /24; в двоичной: 11111111.11111111.11111111. 00000000  
   * /15  в обычной: 255.254.0.0;  в двоичной:  11111111.11111110.00000000.00000000  
   * 11111111.11111111.11111111.11110000 в обычной: 255.255.255.240; в префиксной: /28  
  3. на скриншотах минимальный хост - HostMin, 
  максимальный - HostMax
  * маска /8   
    ![    ](images/1.1.31.png)
  * маска 11111111.11111111.00000000.00000000  
  ![Alt text](images/1.1.32.png)
  * маска 255.255.254.0  
  ![Alt text](images/1.1.33.png)
  * маска /4 
  ![Alt text](images/1.1.34.png)


#### 1.2. localhost
  
  * ipcalc 194.34.23.100 : нельзя  
  ![Alt text](images/1.2.1.png)  
  * ipcalc 127.0.0.2 : можно  
  ![Alt text](images/1.2.2.png)  
  * ipcalc 127.1.0.1 : можно  
  ![Alt text](images/1.2.3.png)  
  * ipcalc 128.0.0.1 : нельзя  
  ![Alt text](images/1.2.4.png)  

#### 1.3. Диапазоны и сегменты сетей  

  1. Какие из перечисленных IP можно использовать в качестве публичного, а какие только в качестве частных:
      * публичные:  
          - 134.43.0.2
          - 172.0.2.1
          - 192.172.0.1
          - 172.68.0.2
          - 192.169.168.1
         

      * только частные   
          - 10.0.0.45
          - 192.168.4.2
          - 172.20.250.4
          - 172.16.255.255
          - 10.10.10.10
        
 2. Какие из перечисленных IP адресов шлюза возможны у сети 10.10.0.0/18:
      - 10.10.0.2
      - 10.10.10.10
      - 10.10.1.255


## Part 2. Статическая маршрутизация между двумя машинами

 + С помощью команды ip a смотрим существующие сетевые интерфейсы
  
  ws1:  
 ![Alt text](images/2.0.ipa.ws1.png) 
 ws2:  
 ![Alt text](images/2.0.ipa.ws2.png)

 + устанавливаем статические адреса, изменив файл /etc/netplan/00-installer-config.yaml  

 ws1 - 192.168.100.10 , маска /16 :  
 ![Alt text](images/2.0.config.ws1.png)

 ws2 - 172.24.116.8 , маска /12 :  
 ![Alt text](images/2.0.config.ws2.png)

 + перезапускаем сервис сети с помощью команды netplan apply; командой netstat -nr проверяем адреса машин
 
 ws1:
 ![Alt text](images/2.0.apply.ws1.png)
 
 ws2:
 ![Alt text](images/2.0.apply.ws2.png)

#### 2.1.  Добавление статического маршрута вручную
+ добаляем маршрут от одной машины к другой и обратно с помощью команды вида ip r add
  ws1:  
  ![Alt text](images/2.1.1.ws1.png)

  ws2:  
  ![Alt text](images/2.1.1.ws2.png)
(netstat -nr для проверки успешного выполнения команды)
+ пингуем соединение между ws1 и ws2 

ws1: 
![Alt text](images/2.1.ping.ws1.png)

ws2: 
![Alt text](images/2.1.ping.ws2.png)

####  2.2. Добавление статического маршрута с сохранением
+ меняем файл /etc/netplan/00-installer-config.yaml в каждой машине, добавляя маршрут от одной машины к другой 

ws1:
![Alt text](images/2.2.1.ws1.png)

ws2: 
![Alt text](images/2.2.1.ws2.png)

+ снова пингуем соединение 

ws1:  
 ![Alt text](images/2.2.2.ws1.png)

ws2:  
![Alt text](images/2.2.2.ws2.png)


## Part 3. Утилита iperf3

#### 3.1. Скорость соединения

+ 8 Mbps = 1 MB/s
+ 100 MB/s = 800000 Kbps
+ 1 Gbps = 1000 Mbps 

#### 3.2. Утилита iperf3

+ измеряем скорость соединения. Для этого на первой машине запустим iperf3 с флагом -s( запуск сервера), а на ws2 в режиме клиент ( iperf3 -c 192.168.100.10 ):

![Alt text](<images/Снимок экрана 2024-06-29 в 21.13.09.png>)

## Part 4. Сетевой экран

#### 4.1. Утилита iptables  


  + изменяем файл /etc/firewall.sh  
   ws1:   
  ![Alt text](images/4.1.0.ws1.png)  
   ws2:  
  ![Alt text](images/4.1.0.ws2.png)   

+  `chmod +x /etc/firewall.sh`  
  `/etc/firewall.sh`  
 ws1:  
 ![Alt text](images/4.1.1.ws1.png)  
 ws2:  
 ![  ](images/4.1.1.ws2.png)  

+ Разница между стратегиями, применёнными в первом и втором файлах, заключается в следующем: в утилите iptables правила выполняются сверху вниз. На первой машине первым указано запрещающее правило на выход, поэтому она не сможет пропинговать другую машину. У второй машины, наоборот - первым указано разрешающее правило, значит она сможет пропинговать другую машину.


#### 4.2 Утилита nmap

+ ws1 `ping 172.24.116.8`:  
  ![Alt text](images/4.2.1.ws1.png)  
  не пингуется
+ ws2 `ping192.168.100.10`:
![Alt text](images/4.2.1.ws2.png) 

+ ws1 `nmap 172.24.116.8`
![Alt text](images/4.2.1.1.nmap.ws1.png)

## Part 5. Статическая маршрутизация сети

#### 5.1. Настройка адресов машин
1. Настраиваем конфигурации машин в /etc/netplan/00-installer-config.yaml  

   + ws11:  
     ![Alt text](images/5.1.0.ws11.png)
   + ws21:  
     ![Alt text](images/5.1.0.ws21.png)
   + ws22:  
     ![Alt text](images/5.1.0.ws22.png)
   + r1:  
     ![Alt text](images/5.1.0.r1.png)
   + r2:  
     ![Alt text](images/5.1.0.r2.png)

2. Командой `ip -4 a` проверяем, что верно задали адреса машин

   + ws11:  
    ![Alt text](images/5.1.1.0ip4.ws11.png)
   + ws21:  
     ![Alt text](images/5.1.1.0ip4.ws21.png)
   + ws22:  
     ![Alt text](images/5.1.1.0ip4.ws22.png)
   + r1:  
     ![Alt text](images/5.1.1.0ip4.r1.png)
   + r2:  
     ![Alt text](images/5.1.1.0ip4.r2.png)

3. Пингуем ws22 с ws21 :  
![Alt text](images/5.1.1.1ping.ws22_ws21.png)

4. Пингуем r1 с ws11 :  
![Alt text](images/5.1.1.1ping.r1_ws1.png)

#### 5.2 Включение переадресации IP-адресов

1. Выполняем на роутерах команду `sysctl -w net.ipv4.ip_forward=1`
   
   + r1:  ![Alt text](images/5.2.1.r1.png)
   + r2:  ![Alt text](images/5.2.1.r2.png)

2. изменяем файл  /etc/sysctl.conf
    + r1:  ![Alt text](images/5.2.2.r1.png)
    + r2 ![Alt text](images/5.2.2.r2.png)

#### 5.3. Установка маршрута по-умолчанию

1. Настраиваем маршрут по умолчанию, для этого изменяем файл `/etc/netplan/00-installer-config.yaml` на каждой рабочей станции
   + ws11:  ![Alt text](images/5.3.1.ws11.png)
   + ws21:  ![Alt text](images/5.3.1.ws21.png)
   + ws22:  ![Alt text](images/5.3.1.ws22.png)
2. Командой `ip r` проверяем, что маршрут добавился в таблицу маршрутизации
   + ws11:  ![Alt text](images/5.3.2.ws11.png)
   + ws21:  ![Alt text](images/5.3.2.ws21.png)
   + ws22:  ![Alt text](images/5.3.2.ws22.png)

3. Пингуем с ws11 роутер r2 и покажем на r2, что пинг доходит. Для этого используем команду `tcpdump -tn -i eth0`
    ![Alt text](images/5.3.3.ping.png)
    ![Alt text](images/5.3.3.ws11_r2.png)


#### 5.4. Добавление статических маршрутов
1. Добавим в роутеры r1 и r2 статические маршруты в файле конфигураций
   + r1:  ![Alt text](images/5.4.1.r1.png)
   + r2:  ![Alt text](images/5.4.1.r2.png)

2. Командой `ip r` проверяем, что маршрут добавился в таблицу маршрутизации
   + r1:  ![Alt text](images/5.4.2.r1.png)
   + r2:  ![Alt text](images/5.4.2.r2.png)

3. Запускаем на ws11 команды `ip r list 10.10.0.0/18` и `ip r list 0.0.0.0/0`  
    + ![Alt text](images/5.4.3.ws11.png)
    + Маршрут для адреса 10.10.0.0/18 был определен не как 0.0.0.0/0, поскольку компьютер ws11 подключен к сети 10.10.0.0/18 через свой IP-адрес 10.10.0.2, а для остальных адресов применяется маршрут по умолчанию.

#### 5.5. Построение списка маршрутизаторов

1. Запускаем на r1 команду дампа: `tcpdump -tnv -i enp0s8`  
  ![Alt text](images/5.5.tcpdump.r1.png)  

2. При помощи утилиты traceroute построим список маршрутизаторов на пути от ws11 до ws21  
    ![Alt text](images/5.5.route.ws11.png)  

Для выявления промежуточных узлов в пути передачи данных, traceroute использует метод отправки последовательности пакетов к конечному узлу, постепенно увеличивая значение TTL (Time To Live) на единицу для каждого следующего пакета. Обычно, это значение ограничивает количество переходов через маршрутизаторы, которые может совершить пакет. Начинается процесс с отправки первого пакета с TTL=1, после чего первый маршрутизатор возвращается с сообщением ICMP, указывающим на невозможность обработки пакета из-за истекшего времени жизни. Traceroute записывает информацию о маршрутизаторе и время, затраченное на прохождение пакета до получения ответа, которая затем выводится на экран пользователя.

Далее, traceroute повторяет попытку отправки пакета, но уже с TTL=2, что позволяет первому маршрутизатору перенаправить пакет дальше по цепочке. Этот цикл продолжается, пока пакет с определенным значением TTL не достигнет конечного узла, после чего процесс трассирования считается завершенным.

В случае, если на конечном узле IP-пакет с TTL=1 не блокируется и не генерирует ICMP-сообщение об истекшем времени жизни, а вместо этого передается приложению, то считается, что пакет достиг своего пункта назначения.  

#### 5.6. Использование протокола ICMP при маршрутизации

1. Запускаем на r1 перехват сетевого трафика, проходящего через enp0s8
    + `tcpdump -n -i enp0s8 icmp` : 
       ![Alt text](images/5.6.r1.png)

2. Пингуем с ws11 несуществующий IP (например, 10.30.0.111)
    + `ping -c 1 10.30.0.111`
       ![Alt text](images/5.6.ws11.ping.png)


## Part 6. Динамическая настройка IP с помощью DHCP 

1. Для r2 настроим в файле `/etc/dhcp/dhcpd.conf` конфигурацию службы DHCP
     + Указываем адрес маршрутизатора по-умолчанию, DNS-сервер и адрес внутренней сети:  ![Alt text](images/6.1.r2.png)  
2. В файле resolv.conf прописываем nameserver 8.8.8.8  
   +  ![Alt text](images/6.2.r2.png)   

3. 
+ Перезагружаем службу DHCP командой `systemctl restart isc-dhcp-server`
 ![Alt text](images/6.3.r2.sys.restIDS.png)
+ Командой `ip a` проверяем, что ws21 получила адрес 
  ![Alt text](images/6.3.ws21.ip_a.png)
+ Пингуем ws22 с ws21 
    ![Alt text](images/6.3.ws22.pingws21.png)

4. Указываем MAC адрес у ws11(10:10:10:10:10:BA), изменяем для этого `/etc/netplan/00-installer-config.yaml`
  + ![Alt text](images/6.4.ws11.png)

5. Для r1 настроим аналогично r2, но сделаем выдачу адресов с жесткой привязкой к MAC-адресу (ws11) 
 +  Настроим в файле `/etc/dhcp/dhcpd.conf` конфигурацию службы DHCP
  ![Alt text](images/6.5.1.png)
 + В файле resolv.conf прописываем nameserver 8.8.8.8 
  ![Alt text](images/6.5.1.1.png)
 + Перезагружаем службу DHCP командой `systemctl restart isc-dhcp-server` (Проверяем статус: `systemctl status isc-dhcp-server`)
  ![Alt text](<images/6.5.1.2(restart IDS+checkup).png>)
 + Командой `ip a` проверяем, что ws11 получила адрес 
  ![Alt text](images/6.5.2.ws11.ipa.png)
 + Пингуем соединение: `ping -c 6 `
  ![Alt text](images/6.5.2.1.ws11.ping.png)

6. Запросим с ws21 обновление ip адреса.
  + Ip до обновления
  ![Alt text](images/6.5.3.1.ws21.ipa.png)
  + С помощью команды `sudo dhclient ` обновляем ip (`-v` для вывода дополнительной информации)
  ![Alt text](images/6.5.3.2.ws21.dhclient.png)
  + Проверяем, обновилось ли ip 
  ![Alt text](images/6.5.3.3.dhclientEnp0s8+ipA.png)
  



## Part 7. NAT

1. В файле /etc/apache2/ports.conf на ws22 и r1 изменяем строку Listen 80 на Listen 0.0.0.0:80
 + r1
  ![Alt text](images/7.1.r1.ports.nano.png)
 + ws22 
  ![Alt text](images/7.1.ws22.nano.png)
2. Запускаем веб-сервер Apache командой `service apache2 start` на ws22 и r1
  + r1
  ![Alt text](images/7.2.r1.apache2.png)
  + ws22
  ![Alt text](images/7.1.ws22.sApache2s.png)

3. Добавляем  в фаервол на r2 следующие правила:
   1) Удаление правил в таблице filter - iptables -F;
   2) Удаление правил в таблице "NAT" - iptables -F -t nat;
   3) Отбрасывать все маршрутизируемые пакеты - iptables --policy FORWARD DROP
     + /etc/firewall.sh 
   ![Alt text](images/7.2.1.r2.nano.png)

4. Запускаем  фаервол
   + `sudo bash /etc/firewall.sh`
    ![Alt text](images/7.2.2.r2.firewall.png)
5. Пингуем соединение между ws22 и r1 
+ ![Alt text](images/7.2.3.r1.pingtows22.png)
+ ![Alt text](images/7.2.3.ws22.pingtor1.png)
+ ws22 не  «пингуется» с r1

6. Добавляем в файл  /etc/firewall.sh ещё одно правило
 +  Разрешаем маршрутизацию всех пакетов протокола ICMP
![Alt text](images/7.3.r2.nano.png)
7. Проверяем соединение ws22 и r1 командой  ping 
  + `ping 10.100.0.11` 
  ![Alt text](images/7.7.ping.png)

8. Добавляем в файл (/etc/firewall.sh) ещё два правила:
  + Включаем SNAT, а именно маскирование всех локальных ip из локальной сети, находящейся за r2 (по обозначениям из Части 5 - сеть 10.20.0.0)
  + Включаем DNAT на 8080 порт машины r2 и добавить к веб-серверу Apache, запущенному на ws22, доступ извне сети
  +  изменённый файл выглядит так
![Alt text](images/7.3.r2.nano.new.png)

9. Проверяем соединение по TCP для SNAT: для этого с ws22 подключимся к серверу Apache на r1 командой `telnet [адрес] [порт]`
+ `telnet 10.100.0.12 80` 
  ![Alt text](images/7.4.ws22.telnet.png)

10.  Проверяем соединение по TCP для DNAT: для этого с r1 подключимся к серверу Apache на ws22 командой `telnet`
  + `telnet 10.20.0.20 8080`
  ![Alt text](images/7.5.r1.telnet.png)


## Part 8.Знакомство с SSH Tunnels

1. Запускаем на r2 фаервол с правилами из Части 7
  + `sudo bash /etc/firewall.sh`
    ![Alt text](<images/Снимок экрана 2024-07-14 в 16.14.51.png>)

2. Запускаем веб-сервер Apache на ws22 только на localhost 
  + в файле /etc/apache2/ports.conf изменяем строку Listen 80 на Listen localhost:80
   ![Alt text](images/8.1.ws22.ports.nano.png)

3. Воспользуемся Local TCP forwarding с ws21 до ws22, чтобы получить доступ к веб-серверу на ws22 с ws21
  + `ssh -L 8080:localhost:80 10.20.0.20`
   ![Alt text](<images/8.ws21.L.to ws22.png>)
  +  подключились к  ws22 
   ![Alt text](images/8.1.ws21.L.ws22.png)

4. Воспользуемся Remote TCP forwarding c ws11 до ws22, чтобы получить доступ к веб-серверу на ws22 с ws11
  + `ssh -R 8080:localhost:80 10.20.0.20`
  ![Alt text](images/8.4.ws11.R.ws22.png)
  

  * для успешного подключения необходимо добавить правила нашему файерволу, чтобы открыть соответствующие порты, необходимые для перенаправления пакетов по ssh (`sudo iptables -A FORWARD -p tcp -m multiport --dports 22,80,8080 -j ACCEPT` и `sudo iptables -A FORWARD -p tcp -m multiport --sports 22,80,8080 -j ACCEPT`); и перезапустить его
  * ![Alt text](images/8newfirewall.png)

5. Для проверки, сработало ли подключение в обоих предыдущих пунктах, переходим во второй терминал (например, клавишами Alt + F2) и выполняем команду `telnet 127.0.0.1(=localhost) 8080`:
  + ws11 
    ![Alt text](images/8.5.1.ws11.png)

  + ws21
    ![Alt text](images/8.5.1.ws21.png)
