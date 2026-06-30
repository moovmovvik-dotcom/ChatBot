# Подробная инструкция по установке 🚀

## Шаг 1: Подготовка

### Windows

1. Скачай Python: https://www.python.org/downloads/
2. При установке отметь ✅ "Add Python to PATH"
3. Установи Git: https://git-scm.com/download/win
4. Скачай Ollama: https://ollama.ai/download/windows

### macOS

```bash
# Установи Homebrew если нету
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Установи Python
brew install python3

# Установи Ollama
brew install ollama
```

### Linux (Ubuntu/Debian)

```bash
# Обнови пакеты
sudo apt update && sudo apt upgrade -y

# Установи Python и pip
sudo apt install python3 python3-pip git -y

# Установи Ollama
curl https://ollama.ai/install.sh | sh
```

---

## Шаг 2: Клонирование репозитория

```bash
git clone https://github.com/moovmovvik-dotcom/ChatBot.git
cd ChatBot
```

---

## Шаг 3: Создание виртуального окружения

### Windows (PowerShell)
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

### macOS/Linux
```bash
python3 -m venv venv
source venv/bin/activate
```

---

## Шаг 4: Установка зависимостей

```bash
pip install -r requirements.txt
```

---

## Шаг 5: Настройка Ollama

### Запусти Ollama сервис

**Windows:**
- Просто открой установленное приложение Ollama

**macOS/Linux:**
```bash
ollama serve
```

### Скачай модель (в отдельном терминале)

```bash
ollama pull mistral
```

Доступные модели:
- `mistral` (7B) - быстрая и качественная ⭐
- `llama2` (7B) - хороший баланс
- `neural-chat` (7B) - оптимизирована для диалогов
- `orca-mini` (3B) - компактная, для слабых ПК

---

## Шаг 6: Получение VK токена

### 1. Создай сообщество ВКонтакте (если нету)

Перейди: https://vk.com/groups.php?action=create

### 2. Получи токен

1. Перейди в сообщество
2. **Управление** → **Приложения** → **Ключи доступа**
3. Скопируй **Токен сообщества**

### 3. Дай права боту

1. **Управление** → **Роли участников**
2. Добавь администратора с правами:
   - ✅ Отправка сообщений
   - ✅ Чтение переписки

---

## Шаг 7: Конфигурация

Скопируй `.env.example` в `.env`:

```bash
# Windows
copy .env.example .env

# macOS/Linux
cp .env.example .env
```

Отредактируй `.env` (открой в блокноте/редакторе):

```env
VK_TOKEN=1a2b3c4d5e6f7g8h9i0j1k2l3m4n5o6p
VK_GROUP_ID=123456789
OLLAMA_MODEL=mistral
OLLAMA_HOST=http://localhost:11434
```

**Где найти:**
- `VK_TOKEN` - скопировал на Шаге 6
- `VK_GROUP_ID` - ID твоего сообщества (в URL: vk.com/club**123456789**)

---

## Шаг 8: Запуск бота

В терминале (где активен venv):

```bash
python bot.py
```

Если всё работает, увидишь:
```
2024-01-15 10:30:45 - root - INFO - VK Bot initialized successfully
2024-01-15 10:30:45 - root - INFO - Bot is running... Press Ctrl+C to stop
```

---

## Шаг 9: Тестирование

1. Отправь личное сообщение боту в ВК
2. Введи: "Привет"
3. Жди 5-30 сек (зависит от модели)
4. Получи ответ от AI! 🎉

Попробуй команды:
- `/help` - справка
- `/reset` - очистить историю
- `/about` - инфо о боте

---

## Решение проблем

### ❌ "ModuleNotFoundError: No module named 'vk_api'"

**Решение:**
```bash
pip install vk-api==11.9.9
```

### ❌ "Cannot connect to Ollama"

**Решение:**
- Убедись, что Ollama запущена (отдельный терминал: `ollama serve`)
- Проверь `OLLAMA_HOST` в `.env`

### ❌ "Invalid access token"

**Решение:**
- Пересчитай токен в управлении сообществом
- Убедись, что токен скопирован без пробелов

### ❌ "Медленный ответ (> 1 минуты)"

**Решение:**
1. Используй компактную модель:
   ```bash
   ollama pull orca-mini
   ```
2. Обнови `.env`:
   ```env
   OLLAMA_MODEL=orca-mini
   ```

### ❌ "Ollama требует много памяти"

**Решение:**
- Используй самую компактную модель:
  ```bash
  ollama pull orca-mini
  ```

---

## Запуск с Docker (опционально)

Если у тебя установлен Docker:

```bash
docker-compose up
```

---

## Полезные команды

```bash
# Активация venv
source venv/bin/activate      # macOS/Linux
.\venv\Scripts\Activate.ps1   # Windows

# Деактивация venv
deactivate

# Просмотр логов Ollama
ollama list

# Удаление модели
ollama rm mistral

# Остановка бота
Ctrl + C

# Переустановка зависимостей
pip install -r requirements.txt --force-reinstall
```

---

## Производительность по моделям

| Модель | Размер | Память | Скорость | Качество |
|--------|--------|--------|----------|----------|
| orca-mini | 3B | 2GB | ⚡⚡⚡ | ⭐⭐ |
| mistral | 7B | 4GB | ⚡⚡ | ⭐⭐⭐⭐ |
| llama2 | 7B | 4GB | ⚡⚡ | ⭐⭐⭐ |
| neural-chat | 7B | 4GB | ⚡⚡ | ⭐⭐⭐⭐ |

---

## Успешно установлено! 🎉

Если есть проблемы - создай Issue на GitHub!

Happy coding! 💻
