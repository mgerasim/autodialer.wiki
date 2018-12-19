1. Установить `fail2ban`
* ```yum install -y fail2ban```
* ```service fail2ban start```
* ```sudo systemctl enable fail2ban```
2. Открыть конфигурационный файл логирования
* ```vi /etc/asterisk/logger.conf```
3. Добавить логирование событий безопасности
* ```messages => notice,warning,error,security```
4. Перезапустить систему логирования
* ```asterisk -x "logger reload"```
5. Выполнить установку ```fail2ban```
* ```yum install fail2ban```
6. Запустить файрвол
* ```systemctl restart firewalld```
7. Включить проверку на блокировку
* ```[asterisk]```
* ```enabled = true```
* ```bantime = 86400```
8. Открыть конфигурационный файл
* ```vi /etc/fail2ban/filter.d/asterisk.conf```
9. Добавить регулярное выражение от драйвера chan_pjsip
* ``` ^(%(__prefix_line)s|\[\]\s*)%(log_prefix)s Request from '.*' failed for '<HOST>(:[0-9]{1,5})?' (.*) - (No matching endpoint found)$ ```
10. Добавить в файл ```jail.conf```

* ```[asterisk-iptables]```
* ```enabled  = true```
* ```filter   = asterisk```
* ```action   = iptables-allports[name=ASTERISK, protocol=all]```
* ```sendmail-whois[name=ASTERISK, dest=root, sender=fail2ban@asterisk]```
* ```logpath  = /var/log/asterisk/messages```
* ```maxretry = 3```
* ```bantime = 259200```
11. Выполнить перезагрузку fail2ban
* ```systemctl stop fail2ban```
* ```systemctl start fail2ban```
или
* ```fail2ban-client reload```
12. Установить автозапуск
* ```chkconfig iptables on```
* ```chkconfig fail2ban on```
13. Просмотреть статус fial2ban
* ```fail2ban-client status asterisk```
* ```fail2ban-client status asterisk-iptables```