# CheburNet

**CheburNet** — это автономный сервис, который каждый час скачивает родительский список VLESS‑серверов, автоматически фильтрует российские узлы, проверяет корректность строк и публикует итоговый файл `cheburnet.txt` в этом репозитории.

Проект работает полностью автоматически:
скачивание → фильтрация → валидация → обновление файла → коммит.

---

## 📄 Актуальный список

Готовый файл доступен по ссылке:

**https://raw.githubusercontent.com/JeBance/CheburNet/gh-pages/cheburnet.txt#CheburNet**

---

## 📱 QR‑код для быстрого доступа

<p align="center">
	<img src="qr-code.png" width="240">
</p>

---

## 🔀 Маршрутизация (⚠️ ВАЖНО ⚠️)

### 1. Откройте настройки списка
<p align="center">
	<img src="img/scr-1.jpg" width="300">
</p>

### 2. Зайдите в настройки маршрутизации
<p align="center">
	<img src="img/scr-2.jpg" width="300">
</p>

### 3. Скопируйте эту ссылку:

```
happ://routing/onadd/eyJOYW1lIjoiU2lyaXVzIiwiR2xvYmFsUHJveHkiOiJ0cnVlIiwiVXNlQ2h1bmtGaWxlcyI6InRydWUiLCJSZW1vdGVEbnMiOiI4LjguOC44IiwiRG9tZXN0aWNEbnMiOiI3Ny44OC44LjgiLCJSZW1vdGVETlNUeXBlIjoiRG9IIiwiUmVtb3RlRE5TRG9tYWluIjoiaHR0cHM6Ly84LjguOC44L2Rucy1xdWVyeSIsIlJlbW90ZUROU0lQIjoiOC44LjguOCIsIkRvbWVzdGljRE5TVHlwZSI6IkRvSCIsIkRvbWVzdGljRE5TRG9tYWluIjoiaHR0cHM6Ly83Ny44OC44LjgvZG5zLXF1ZXJ5IiwiRG9tZXN0aWNETlNJUCI6Ijc3Ljg4LjguOCIsIkdlb2lwdXJsIjoiaHR0cHM6Ly9jZG4uanNkZWxpdnIubmV0L2doL2h5ZHJhcG9uaXF1ZS9yb3Njb212cG4tZ2VvaXBAMjAyNjA3MTQwNTM4L3JlbGVhc2UvZ2VvaXAuZGF0IiwiR2Vvc2l0ZXVybCI6Imh0dHBzOi8vY2RuLmpzZGVsaXZyLm5ldC9naC9oeWRyYXBvbmlxdWUvcm9zY29tdnBuLWdlb3NpdGVAMjAyNjA0MTUyMjM1L3JlbGVhc2UvZ2Vvc2l0ZS5kYXQiLCJMYXN0VXBkYXRlZCI6IjE3ODQwMDc1NzUiLCJEbnNIb3N0cyI6eyJsa2ZsMi5uYWxvZy5ydSI6IjIxMy4yNC42NC4xNzUiLCJsa25wZC5uYWxvZy5ydSI6IjIxMy4yNC42NC4xODEifSwiUm91dGVPcmRlciI6ImJsb2NrLXByb3h5LWRpcmVjdCIsIkRpcmVjdFNpdGVzIjpbImdlb3NpdGU6cHJpdmF0ZSIsImdlb3NpdGU6Y2F0ZWdvcnktcnUiLCJnZW9zaXRlOndoaXRlbGlzdCIsImdlb3NpdGU6bWljcm9zb2Z0IiwiZ2Vvc2l0ZTphcHBsZSIsImdlb3NpdGU6ZXBpY2dhbWVzIiwiZ2Vvc2l0ZTpyaW90IiwiZ2Vvc2l0ZTplc2NhcGVmcm9tdGFya292IiwiZ2Vvc2l0ZTpzdGVhbSIsImdlb3NpdGU6dHdpdGNoIiwiZ2Vvc2l0ZTpwaW50ZXJlc3QiLCJnZW9zaXRlOmZhY2VpdCJdLCJEaXJlY3RJcCI6WyJnZW9pcDpwcml2YXRlIiwiZ2VvaXA6ZGlyZWN0Il0sIlByb3h5U2l0ZXMiOlsiZ2Vvc2l0ZTpnb29nbGUtcGxheSIsImdlb3NpdGU6Z2l0aHViIiwiZ2Vvc2l0ZTp0d2l0Y2gtYWRzIiwiZ2Vvc2l0ZTp5b3V0dWJlIiwiZ2Vvc2l0ZTp0ZWxlZ3JhbSJdLCJQcm94eUlwIjpbXSwiQmxvY2tTaXRlcyI6WyJnZW9zaXRlOndpbi1zcHkiLCJnZW9zaXRlOnRvcnJlbnQiLCJnZW9zaXRlOmNhdGVnb3J5LWFkcyJdLCJCbG9ja0lwIjpbXSwiRG9tYWluU3RyYXRlZ3kiOiJJUElmTm9uTWF0Y2giLCJGYWtlRE5TIjoiZmFsc2UifQo=
```

### 4. Нажмите три точки в правом верхнем углу
<p align="center">
	<img src="img/scr-3.jpg" width="300">
</p>

### 5. Нажмите "Импорт из буфера обмена"
<p align="center">
	<img src="img/scr-4.jpg" width="300">
</p>

### 6. Выберите появившееся правило и включите маршрутизацию
<p align="center">
	<img src="img/scr-5.jpg" width="300">
</p>

---

## 🧩 Что делает скрипт

- скачивает родительский список VLESS‑конфигураций
- выделяет только российские узлы
- проверяет корректность каждой строки
- формирует чистый список `cheburnet.txt`
- ведёт лог обновлений (`update.log`)
- автоматически коммитит изменения в репозиторий

---

## 📦 Источник данных и благодарность автору

Проект **CheburNet** использует открытый список VLESS‑конфигураций из родительского репозитория:

**https://github.com/zieng2/wl**

Если вам полезен этот проект, вы можете поддержать автора оригинального списка — это поможет ему продолжать работу и развивать инфраструктуру.

---

## ⚙ Режимы запуска

### Однократный запуск (для cron или ручного обновления)

`node update.js`

Скрипт выполнит обновление один раз и завершит работу.

---

### Фоновый режим (daemon)

`node update.js --daemon`

Скрипт будет работать как автономный демон, выполняя обновление раз в сутки.

Чтобы демон не блокировал терминал, его следует запускать в фоне средствами оболочки.

---

## 🚀 Запуск демона в фоне

### Termux / Android

`nohup node update.js --daemon > daemon.log 2>&1 &`

### Linux / macOS

`node update.js --daemon > daemon.log 2>&1 &
disown`

### Windows PowerShell

`Start-Process node -ArgumentList "update.js --daemon"`

---

## 🔍 Проверка, что демон работает

### Termux / Linux / macOS

`ps aux | grep update.js`

Если демон активен, в выводе будет строка с `node update.js --daemon`.

### Windows PowerShell

`Get-Process node`

---

## 📝 Логи демона

Все события записываются в:

`update.log`

А вывод фонового процесса — в:

`daemon.log`

---

## 📜 Лицензия

Свободное использование.
Проект создан для удобства и автоматизации.

