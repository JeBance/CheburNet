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
happ://routing/add/eyJibG9ja2lwIjpbXSwiYmxvY2tzaXRlcyI6WyJnZW9zaXRlOndpbi1zcHkiLCJnZW9zaXRlOnRvcnJlbnQiLCJnZW9zaXRlOmNhdGVnb3J5LWFkcyJdLCJkaXJlY3RpcCI6WyJnZW9pcDpwcml2YXRlIiwiZ2VvaXA6ZGlyZWN0Il0sImRpcmVjdHNpdGVzIjpbImdlb3NpdGU6cHJpdmF0ZSIsImdlb3NpdGU6Y2F0ZWdvcnktcnUiLCJnZW9zaXRlOndoaXRlbGlzdCIsImdlb3NpdGU6bWljcm9zb2Z0IiwiZ2Vvc2l0ZTphcHBsZSIsImdlb3NpdGU6ZXBpY2dhbWVzIiwiZ2Vvc2l0ZTpyaW90IiwiZ2Vvc2l0ZTplc2NhcGVmcm9tdGFya292IiwiZ2Vvc2l0ZTpzdGVhbSIsImdlb3NpdGU6dHdpdGNoIiwiZ2Vvc2l0ZTpwaW50ZXJlc3QiLCJnZW9zaXRlOmZhY2VpdCJdLCJkbnNob3N0cyI6eyJsa2ZsMi5uYWxvZy5ydSI6IjIxMy4yNC42NC4xNzUiLCJsa25wZC5uYWxvZy5ydSI6IjIxMy4yNC42NC4xODEifSwiZG9tYWluc3RyYXRlZ3kiOiJJUElmTm9uTWF0Y2giLCJkb21lc3RpY2Ruc2RvbWFpbiI6Imh0dHBzOi8vNzcuODguOC44L2Rucy1xdWVyeSIsImRvbWVzdGljZG5zaXAiOiI3Ny44OC44LjgiLCJkb21lc3RpY2Ruc3R5cGUiOiJEb0giLCJmYWtlZG5zIjpmYWxzZSwiZ2VvaXB1cmwiOiJodHRwczovL2dpdGh1Yi5jb20vSmVCYW5jZS9DaGVidXJOZXQvcmF3L3JlZnMvaGVhZHMvZ2gtcGFnZXMvZ2VvaXAuZGF0IiwiZ2Vvc2l0ZXVybCI6Imh0dHBzOi8vZ2l0aHViLmNvbS9KZUJhbmNlL0NoZWJ1ck5ldC9yYXcvcmVmcy9oZWFkcy9naC1wYWdlcy9nZW9zaXRlLmRhdCIsImdsb2JhbHByb3h5Ijp0cnVlLCJsYXN0dXBkYXRlZCI6IjE3ODQwMDc1NzUiLCJuYW1lIjoiQ2hlYnVyTmV0IiwicHJveHlpcCI6W10sInByb3h5c2l0ZXMiOlsiZ2Vvc2l0ZTpnb29nbGUtcGxheSIsImdlb3NpdGU6Z2l0aHViIiwiZ2Vvc2l0ZTp0d2l0Y2gtYWRzIiwiZ2Vvc2l0ZTp5b3V0dWJlIiwiZ2Vvc2l0ZTp0ZWxlZ3JhbSJdLCJyZW1vdGVkbnNkb21haW4iOiJodHRwczovLzguOC44LjgvZG5zLXF1ZXJ5IiwicmVtb3RlZG5zaXAiOiI4LjguOC44IiwicmVtb3RlZG5zdHlwZSI6IkRvSCIsInJvdXRlb3JkZXIiOiJibG9jay1wcm94eS1kaXJlY3QifQ==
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

