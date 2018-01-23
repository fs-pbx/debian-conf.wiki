1. Замена стандартного порта  `vi /etc/ssh/sshd_config` замена Port 22 на любой другой
2. Отключение доступа root по ssh `vi /etc/ssh/sshd_config`  PermitRootLogin = no
3. Перезапуск сервиса systemctl restart sshd
