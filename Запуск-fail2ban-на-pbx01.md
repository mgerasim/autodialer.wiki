1. Выполнить команду
* ```systemctl start fail2ban```
2. Проверить статус
* ```fail2ban-client status```

Получаем статус:

```
Status
|- Number of jail:	7
`- Jail list:		apache-tcpwrapper, recidive, ssh-iptables, apache-badbots, pbx-gui, asterisk-iptables, vsftpd-iptables
```