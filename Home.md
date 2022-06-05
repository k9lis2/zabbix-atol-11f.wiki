# Welcome to the zabbix-atol-11f wiki!

Подразумевается что у вас уже есть рабочий zabbix сервер 5.4.9 версии и выше, и zabbix agent 5 и выше (не Zabbix agent2), на целевой машине с кассой, а также python версии 2.5.X.

1. Для работы, скопируйте файлы [kktatolmetrics.py](https://github.com/k9lis2/zabbix-atol-11f/blob/main/kktatolmetrics.py) и [data.json](https://github.com/k9lis2/zabbix-atol-11f/blob/main/data.json) в корень каталога с агентом, убедитесь что [data.json](https://github.com/k9lis2/zabbix-atol-11f/blob/main/data.json) доступен для перезаписи.
2. Далее из папки с драйвером атол, скопируйте библиотеку libfptr10, так же в корень агента.
3. В конфиг агента добавьте следующую строчку `AllowKey=system.run[*] AllowKey=system.run[python kktatolmetrics.py ModelKKT]`
4. И наконец, откройте ваш zabbix сервер, откройте "Настройка >> Шаблоны >> Импортировать" и выберете файл [zbx_export_templates.xml](https://github.com/k9lis2/zabbix-atol-11f/blob/main/zbx_export_templates.xml)

Вот примеры того, что можно настроить в дашборде с получаемыми параметрами:
![](https://github.com/k9lis2/zabbix-atol-11f/blob/main/dash_1.jpg?raw=true)
![](https://github.com/k9lis2/zabbix-atol-11f/blob/main/dash_2.jpg?raw=true)
![](https://github.com/k9lis2/zabbix-atol-11f/blob/main/dash_3.jpg?raw=true)