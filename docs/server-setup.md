
## 10. Ansible

- **Коллекции:** устанавливаются командой `ansible-galaxy collection install -r ansible/requirements.yml` (`ansible.posix`, `community.docker`, `community.general`).
- **Инвентари:**
  - `ansible/inventory/bootstrap.ini` — первичный вход по паролю под `student` для чистого снимка;
  - `ansible/inventory/prod.ini` — основной инвентарь (используется по умолчанию в `ansible.cfg`), вход по ключу `~/.ssh/devops_vm` под `devops`.
- **Роли в `ansible/site.yml`:**
  - `base` — проверка ОС Ubuntu `24.04`/`26.04` amd64, базовые пакеты, подключение репозитория и установка Docker Engine;
  - `ssh` — создание `devops`, установка ключа, беспарольный `sudo`, отключение `root`- и парольного входа по SSH, настройка UFW (`22`, `80`);
  - `nginx` — установка Nginx и настройка reverse proxy с порта `80` на `127.0.0.1:5000`;
  - `app` — добавление `devops` в группу `docker`, загрузка `ghcr.io/d0n1s1m0/devops-ci-app`, запуск контейнера и проверка `/health`.
- **Основные команды (из `ansible/`):**
  - первичная настройка: `ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass`;
  - повторный запуск / устранение drift: `ansible-playbook site.yml`;
  - аудит состояния: `ansible-playbook verify.yml`.
- **Обновление версии:** смена `app_tag` (полный SHA коммита) в `ansible/group_vars/all.yml` и повторный запуск `ansible-playbook site.yml`.
