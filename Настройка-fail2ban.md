1. Открыть конфигурационный файл логирования
* ```vi /etc/asterisk/logger.conf```
2. Добавить логирование событий безопасности
* ```messages => notice,warning,error,security```
3. Перезапустить систему логирования
* ```asterisk -x "logger reload"```
4. Выполнить установку ```fail2ban```
* ```yum install fail2ban```
5. Запустить файрвол
* ```systemctl restart firewalld```
6. Включить проверку на блокировку
* ```[asterisk]```
* ```enabled = true```
* ```bantime = 86400```
7. Открыть конфигурационный файл
* ```vi /etc/fail2ban/filter.d/asterisk.conf```
8. Добавить регулярное выражение от драйвера chan_pjsip
* ``` ^(%(__prefix_line)s|\[\]\s*)%(log_prefix)s Request from '.*' failed for '<HOST>(:[0-9]{1,5})?' (.*) - (No matching endpoint found)$ ```
9. Выполнить перезагрузку fail2ban
* ```systemctl stop fail2ban```
* ```systemctl start fail2ban```
или
* ```fail2ban-client reload```
10. Установить автозапуск
* ```chkconfig iptables on```
* ```chkconfig fail2ban on```
11. Просмотреть статус fial2ban
* ```fail2ban-client status asterisk```