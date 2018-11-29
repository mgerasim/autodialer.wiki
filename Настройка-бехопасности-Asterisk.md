1. Отключить каналы и сервисы, которые не используются
* ```vi /etc/asterisk/modules.conf ```
* ```noload => chan_mgcp.so```
* ```noload => chan_skinny.so ```
* ```noload => chan_oss.so```
2. Убрать доступ к внутренним номерам
* ```vi /etc/asterisk/sip.conf```
* ```alwaysauthreject=yes```
3. Использвать нестандартные порты
* ```vi /etc/asterisk/sip.conf```
* ```tcpbindport=5172```
* ```vi /etc/asterisk/iax.conf```
* ```bindport=7324```
4. Отключить гостевые вызовы
* ```vi /etc/asterisk/sip.conf ```
* ```allowguest=no ```
5. Отключить ответ о неверном пароле
* ```vi /etc/asterisk/sip.conf ```
* ```alwaysauthreject=yes ```