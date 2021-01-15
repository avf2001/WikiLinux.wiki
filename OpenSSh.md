$ ssh-keygen
После генерации ключа
$ ssh-copy-id username@server_ip_address
Проверка подключения
$ ssh 'username@server_ip_address'
Подключение должно пройти без запроса пароля.

Windows
=======
На удаленном сервере
--------------------
Создаем пользователя
$ sudo adduser username
Добавляем пользователя в группу sudo
$ sudo usermod -aG sudo username
Проверяем есть ли пользователь в группе sudo
$ grep username /etc/group

На компьютере с Windows
-----------------------
Запускаем PyttyGen. Кнопка Generate. Окно не закрываем.
Подключиться с помощью Putty к удаленному серверу. Аутентификация по логину и паролю.
$ mkdir .ssh
$ chmod 700 .ssh
$ cd .ssh
$ touch authorized_keys
$ chmod 600 authorized_keys

Возвращаемся к PuttyGen. Копируем в буфер обмена Public Key.

Возвращаемся к подключению к удаленному серверу
$ echo "paste public key here" >> authorized_keys

Возвращаемся к PuttyGen. Save Public Key.
Устанавливаем KeyPhrase. Save Private Key.

Putty: Connection - SSH - Auth. Private Key file for authentication. Выбрать сохраненный файл.
Save Session.