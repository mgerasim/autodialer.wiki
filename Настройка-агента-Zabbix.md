1. Выполнить установку агента
* ```rpm -Uvh https://repo.zabbix.com/zabbix/3.2/rhel/7/x86_64/zabbix-release-3.2-1.el7.noarch.rpm```
* ```yum install -y zabbix-agent```
2. Выполнить конфигурацию агента
* ```vi /etc/zabbix/zabbix_agentd.conf```
3. Прописать значения
* ```Server=zbx01```
* ```Hostname= ... ```
4. Запустить сервис
* ```systemctl enable zabbix-agent```
* ```systemctl start zabbix-agent```
* ```systemctl status zabbix-agent```
5. Прописать алиас сервера Zabbix
* ```vi /etc/hosts```
* ```zbx01 IP```
