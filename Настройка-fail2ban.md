1. Открыть конфигурационный файл логирования
* ```vi /etc/asterisk/logger.conf```
2. Добавить логирование событий безопасности
* ```messages => notice,warning,error,security```
3. Перезапустить систему логирования
* ```asterisk -x "logger reload"```
4. 
 