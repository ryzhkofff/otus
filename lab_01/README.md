# Лабораторная работа 1. Базовая настройка коммутатора
## Топология 
<img width="388" height="163" alt="image" src="https://github.com/user-attachments/assets/2756d7e0-cf18-4db3-9d9f-5b7c69c80ca5" />


## Таблица адресации
Устройство | Интерфейс | IP-адрес / префикс
------------- | ------------- | -------------
S1  | VLAN 1 | 192.168.1.2 255.255.255.0
PC-A  | NIC | 192.168.1.10 255.255.255.0

## Задачи

### Часть 1. Создание сети и проверка настроек коммутатора по умолчанию

#### Шаг 1. Создайте сеть согласно топологии.
a.	Подсоедините консольный кабель, как показано в топологии. На данном этапе не подключайте кабель Ethernet компьютера PC-A.  
Примечание. При использовании Netlab отключите интерфейс F0/6 на коммутаторе S1. Это имеет такой же эффект, как отсоединение компьютера PC-A от коммутатора S1.  
<img width="388" height="163" alt="image" src="https://github.com/user-attachments/assets/0c4f45f8-ac85-4503-ad28-c22e1a4281e5" />  

b.	Установите консольное подключение к коммутатору с компьютера PC-A с помощью Tera Term или другой программы эмуляции терминала.  
Вопрос: Почему нужно использовать консольное подключение для первоначальной настройки коммутатора? Почему нельзя подключиться к коммутатору через Telnet или SSH?  
Ответ: Потому что мы его еще пока не настроили.  
<img width="700" height="713" alt="image" src="https://github.com/user-attachments/assets/67bd0eab-14cc-4bcf-810f-bf003f310dd5" />

#### Шаг 2. Проверьте настройки коммутатора по умолчанию.
Установили пароль на режим админа.  
<img width="700" height="713" alt="image" src="https://github.com/user-attachments/assets/07d30a80-1e77-46ab-8d0a-4e3595ac823e" />  

a.	Вывели конфигурацию  
<img width="700" height="713" alt="image" src="https://github.com/user-attachments/assets/c8f2184d-5216-4c00-8fdd-d40178bc8e04" />  

b.	Изучите текущий файл running configuration.
Вопросы:
Сколько интерфейсов FastEthernet имеется на коммутаторе 2960? - Ответ: 24 
Сколько интерфейсов Gigabit Ethernet имеется на коммутаторе 2960? - Ответ: 2
<img width="700" height="713" alt="image" src="https://github.com/user-attachments/assets/432b76c2-ddd9-47c0-a8e1-4fc00604796f" />  
Каков диапазон значений, отображаемых в vty-линиях? - Ответ: 0 - 15  
<img width="700" height="713" alt="image" src="https://github.com/user-attachments/assets/ed34333f-fb87-4df0-bf20-e48bfbf2774a" />

c.	Изучите файл загрузочной конфигурации (startup configuration), который содержится в энергонезависимом ОЗУ (NVRAM).
Вопрос:
Почему появляется это сообщение? - Ответ: не совсем понял вопрос, но вот мы скопировали из оперативной памяти конфиг:  
<img width="700" height="713" alt="image" src="https://github.com/user-attachments/assets/7889889b-a718-4931-b56b-9e13cdfce5b5" />
А вот мы его вывели:  
<img width="700" height="713" alt="image" src="https://github.com/user-attachments/assets/a55be083-40fa-4c21-afae-ed1ca3a7ee3f" />


d.	Изучите характеристики SVI для VLAN 1.
Вопросы:
Назначен ли IP-адрес сети VLAN 1?
Данный интерфейс включен?  

Интерфейс был выключен, но айпишник был назначен (я ранее назначил). На скрине еще раз показываю что сделал (какие команды) и что ранее в конфиге он был назначен и так

<img width="700" height="713" alt="image" src="https://github.com/user-attachments/assets/f881598a-676e-4d77-8397-b459bf2fbc7d" />  
<img width="700" height="713" alt="image" src="https://github.com/user-attachments/assets/2f12addb-6a30-481b-a207-2db9161de927" />

e.	Изучите IP-свойства интерфейса SVI сети VLAN 1.
Вопрос:
Какие выходные данные вы видите? - Ответ: вопрос я не понял

f.	Подсоедините кабель Ethernet компьютера PC-A к порту 6 на коммутаторе и изучите IP-свойства интерфейса SVI сети VLAN 1. Дождитесь согласования параметров скорости и дуплекса между коммутатором и ПК.
Вопрос:
Какие выходные данные вы видите? - Ответ: ну я вижу, что порты поднялись и все ок  
<img width="700" height="244" alt="image" src="https://github.com/user-attachments/assets/d7fbee7e-1826-40a6-9486-183ab5821042" />


g.	Изучите сведения о версии ОС Cisco IOS на коммутаторе.
Вопросы:
Под управлением какой версии ОС Cisco IOS работает коммутатор?
Как называется файл образа системы?  

<img width="700" height="708" alt="image" src="https://github.com/user-attachments/assets/0ec2ec46-d1b7-4372-ad1d-6b021cab3eec" />


h.	Изучите свойства по умолчанию интерфейса FastEthernet, который используется компьютером PC-A.
Switch# show interface f0/6 
Вопрос:
Интерфейс включен или выключен? - Ответ: выключен  
<img width="700" height="708" alt="image" src="https://github.com/user-attachments/assets/15e60787-f5f2-432b-a054-b377ffbdaa45" />

Что нужно сделать, чтобы включить интерфейс? - Ответ: включил его командами interface f0/6 и потому no shutdown  

<img width="700" height="708" alt="image" src="https://github.com/user-attachments/assets/8ccf2baa-a482-4833-ab8e-914e7e318ed3" />

i.	Изучите флеш-память.
Выполните одну из следующих команд, чтобы изучить содержимое флеш-каталога.
Switch# show flash 
Switch# dir flash: 
В конце имени файла указано расширение, например .bin. Каталоги не имеют расширения файла.  

<img width="700" height="708" alt="image" src="https://github.com/user-attachments/assets/ea4d4bcb-302f-47df-a8fe-efa76f4ff001" />

Вопрос:
Какое имя присвоено образу Cisco IOS?
<img width="484" height="675" alt="image" src="https://github.com/user-attachments/assets/d3465e20-1bef-461f-9726-8a350b3c76b6" />




### Часть 2. Создание сети и настройка основных параметров устройства.
<ul>
  <li>Настройте базовые параметры коммутатора.</li>
  <li>Настройте IP-адрес для ПК.</li>
</ul>

### Часть 3. Проверка сетевых подключений.
<ul>
  <li>Отобразите конфигурацию устройства.</li>
  <li>Протестируйте сквозное соединение, отправив эхо-запрос.</li>
  <li>Протестируйте возможности удаленного управления с помощью Telnet.</li>
</ul>



