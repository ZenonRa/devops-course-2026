# Настройка учебного сервера

## 10. Ansible

Управляющий узел: Ubuntu 24.04 в WSL. Управляемый узел: Ubuntu Server 24.04 в VirtualBox, имя `devops-vm`, Host-only IP `192.168.56.101`, SSH на порту 22.

Каталог проекта: `ansible/`. Первичная настройка использует `inventory/bootstrap.ini` (пользователь `student`); дальнейшие запуски используют `inventory/prod.ini` (пользователь `devops`, отдельный SSH-ключ на управляющем узле).

Роли:

- `base`: базовые пакеты, официальный репозиторий Docker и служба Docker.
- `ssh`: пользователь автоматизации, ключ, sudo, hardening SSH и UFW.
- `nginx`: reverse proxy и проверка конфигурации перед reload.
- `app`: загрузка проверенного образа и управление контейнером.

Образ: `ghcr.io/zenonra/devops-10-ci-app`. SHA: `d7e887011bef38a35943920b51680504d350f36f`. Порт контейнера 5000 привязан к loopback, внешняя проверка выполняется по HTTP через Nginx на порту 80: `http://192.168.56.101/health`.

Команды выполняются из каталога `ansible`:

```bash
ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass
ansible-playbook site.yml
ansible-playbook verify.yml
```

Файл `group_vars/all.yml` содержит версию приложения; секреты и закрытый ключ не хранятся в репозитории.
