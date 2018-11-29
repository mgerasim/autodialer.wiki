1. Отключить каналы и сервисы, которые не используются
* ```vi /etc/asterisk/modules.conf ```
* ```noload => chan_mgcp.so```
* ```noload => chan_skinny.so ```
* ```noload => chan_oss.so```
2.