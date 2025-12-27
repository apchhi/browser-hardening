# browser-hardening

# 🛡️ Browser Hardening Guide  
**Tor Browser + Firefox-clean + Firefox-dirty**  
**Firejail-based isolation & hardening**

Этот документ описывает, как усилить безопасность браузеров в Linux с помощью Firejail, используя:

- отдельные `$HOME` для каждого браузера  
- seccomp  
- ограничение capabilities  
- запрет D-Bus  
- запрет WebGL  
- запрет доступа к устройствам  
- ограничение `/proc` и `/dev`  
- изоляцию временных каталогов  
- контроль доступа к файлам  

Это финальный слой браузерной безопасности в архитектуре **clean / dirty / tor**.

---

# 📌 Цели усиления

- минимизировать поверхность атаки браузеров  
- исключить доступ к чувствительным данным  
- исключить межпрофильные утечки  
- исключить fingerprinting через WebGL/3D  
- исключить IPC‑каналы  
- исключить доступ к устройствам  
- обеспечить reproducible sandbox  

---

# 🧩 1. Усиление Tor Browser

Файл:

```
sudo nano /etc/firejail/tor-browser.profile
```

Содержимое:

```bash
# Tor Browser Firejail profile (hardened)

private-tmp
private-cache

# Блокируем LAN, оставляем только Tor
netfilter

# capabilities
caps.drop all
noroot
nogroups
nonewprivs

# dev/proc ограничения
private-dev
restrict-namespaces
seccomp

# IPC / D-Bus
nodbus

# WebGL / GPU
no3d
novideo

# По желанию:
# noaudio

# Запрет доступа к пользовательским файлам
blacklist ~/.ssh
blacklist ~/Documents
blacklist ~/Downloads
blacklist ~/.local/share/containers
blacklist ~/.local/share/podman
blacklist ~/.local/share/docker

# Разрешаем доступ к каталогу Tor Browser
whitelist ~/tor-browser
```

---

# 🧩 2. Усиление Firefox-clean

Файл:

```
sudo nano /etc/firejail/firefox-clean.profile
```

Содержимое:

```bash
# Firefox CLEAN profile (hardened)

include /etc/firejail/firefox.profile

# Полная изоляция домашнего каталога
private ~/clean
private-tmp
private-cache

# capabilities
caps.drop all
noroot
nogroups
nonewprivs

# dev/proc ограничения
private-dev
restrict-namespaces
seccomp

# IPC / D-Bus
nodbus

# WebGL / GPU
no3d
novideo

# По желанию:
# noaudio

# Запрет доступа к чувствительным данным
blacklist ~/.ssh
blacklist ~/.local/share/containers
blacklist ~/.local/share/podman
blacklist ~/.local/share/docker

# Firefox создаёт профиль внутри ~/clean/.mozilla
# Ничего не whitelist’им из внешнего ~/.mozilla
```

---

# 🧩 3. Усиление Firefox-dirty

Файл:

```
sudo nano /etc/firejail/firefox-dirty.profile
```

Содержимое:

```bash
# Firefox DIRTY profile (hardened but functional)

include /etc/firejail/firefox.profile

# Изолированный дом
private ~/dirty
private-tmp
private-cache

# dirty может иметь LAN — оставляем без netfilter
#netfilter

# capabilities
caps.drop all
noroot
nogroups
nonewprivs

# dev/proc ограничения
private-dev
restrict-namespaces
seccomp

# IPC / D-Bus
nodbus

# WebGL / GPU
no3d
novideo

# По желанию:
# noaudio

# Запрет доступа к чувствительным данным
blacklist ~/.ssh
blacklist ~/.local/share/containers
blacklist ~/.local/share/podman
blacklist ~/.local/share/docker

# Разрешаем доступ к рабочим каталогам
whitelist ~/Downloads
whitelist ~/Documents
```

---

# 🧪 4. Проверка усиления

## Проверка seccomp

```
firejail --join=<PID> -- grep Seccomp /proc/self/status
```

Ожидаем:

```
Seccomp: 2
```

## Проверка capabilities

```
firejail --join=<PID> -- capsh --print
```

Ожидаем:

```
Current: =
```

## Проверка D-Bus

```
firejail --join=<PID> -- env | grep -i dbus
```

Ожидаем пустой вывод.

## Проверка WebGL

В браузере:

- `about:support`  
- WebGL → disabled  
- GPU → software only  

## Проверка доступа к файлам

```
firejail --join=<PID> -- ls ~/Documents
```

Ожидаем:

```
No such file or directory
```

(кроме Firefox-dirty, где whitelist разрешён)

---

# 🛡️ 5. Что даёт это усиление

### ✔ минимальная поверхность атаки  
### ✔ отсутствие межпрофильных утечек  
### ✔ отсутствие доступа к чувствительным данным  
### ✔ отсутствие аппаратного ускорения → меньше fingerprinting  
### ✔ отсутствие D-Bus → меньше IPC‑атак  
### ✔ seccomp → защита от эксплойтов  
### ✔ capabilities → браузер не может повысить привилегии  
### ✔ private‑дом → чистая среда  
### ✔ reproducible sandbox  

---

# 📌 6. Совместимость

Работает на:

- Fedora  
- Arch  
- Debian  
- Ubuntu  
- openSUSE  
- Gentoo  

---

# 📦 7. Структура clean / dirty / tor

```
~/clean/        → Firefox-clean (изолированный)
~/dirty/        → Firefox-dirty (рабочий)
~/tor/          → Tor Browser (изолированный)
```

---
