## Part 1. Инструмент ipcalc

#### 1.1  Сети и маски <br>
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

3. Пингуем 





