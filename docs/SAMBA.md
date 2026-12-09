### Обновить
`sudo apt update`

### Установить самбу
`sudo apt install -y samba samba-common-bin`

### Отредактировать конфиг.
`sudo nano /etc/samba/smb.conf`

### Добавь в конец файла:

`nasuser` — плейсхолдер, укажите своего пользователя хоста (у которого есть доступ к каталогу share).

```
[share]
    comment = Home NAS Public Share
    path = /mnt/media/volume-a/share
    browseable = yes
    read only = no
    guest ok = yes
    guest only = yes
    create mask = 0775
    directory mask = 0775
    force user = nasuser
    force group = nasuser
    vfs objects = catia fruit streams_xattr
```
### Перезапустить самбу.
`sudo systemctl restart smbd nmbd`