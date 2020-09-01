# FydneLegacy-Multipurpose

> Легендарный многофункциональный бот с веб-панелью управления

[![Discord.js](https://img.shields.io/badge/discord.js-v12.x-blue.svg)](https://discord.js.org)
[![Node.js](https://img.shields.io/badge/node.js-14.x-green.svg)](https://nodejs.org)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## 📋 О проекте

Легендарный многофункциональный бот с веб-панелью управления

Разработан в **2020 году** с использованием современных технологий Discord.js. Этот бот был создан для решения конкретных задач и прошел проверку временем на реальных серверах.

## ✨ Основные возможности

🎯 Модульная система команд
📦 Легкое добавление новых функций
💾 Интеграция с MongoDB
⚡ Оптимизированная производительность
🔧 Гибкая конфигурация

## 🛠 Технологии

- **Discord.js 12, Express, MongoDB, Dashboard**
- **База данных:** MongoDB (Mongoose)
- **Архитектура:** Модульная command handler

## 📦 Установка

```bash
# 1. Клонируйте репозиторий
git clone https://github.com/uwu-loli/fydnelegacy-multipurpose.git
cd fydnelegacy-multipurpose

# 2. Установите зависимости
npm install

# 3. Создайте .env файл (см. .env.example)
cp .env.example .env
nano .env

# 4. Запустите бота
npm start
```

## ⚙️ Настройка

1. Настройте MongoDB:
   ```env
   MONGODB_URI=mongodb://localhost:27017/botdb
   ```

2. Конфигурация бота:
   ```env
   DISCORD_TOKEN=ваш_токен_бота
   PREFIX=!
   ```

3. Настройте модули в `config.json`

## 🚀 Запуск

### Режим разработки
```bash
npm run dev
```

### Production режим
```bash
npm start
```

### С PM2 (рекомендуется для продакшена)
```bash
pm2 start ecosystem.config.js
pm2 save
```

## 📝 Команды

См. полный список команд в файле `COMMANDS.md` или используйте команду `!help` в Discord.

## 🔧 Конфигурация

Основные настройки находятся в:
- `.env` - токены и ключи API
- `config.json` - параметры бота
- `config/` - дополнительные конфигурации модулей

## 🐛 Известные проблемы

- Бот разработан для Discord.js 12.x, может требовать обновления для новых версий
- Некоторые зависимости могут быть устаревшими - обновите их осторожно

## 📚 Полезные ссылки

- [Discord.js Documentation](https://discord.js.org)
- [Discord Developer Portal](https://discord.com/developers)
- [MongoDB Documentation](https://docs.mongodb.com) (если используется)

## 🤝 Автор

**uwu-loli**
- GitHub: [@uwu-loli](https://github.com/uwu-loli)
- Discord: uwu-loli

## 📄 Лицензия

Этот проект распространяется под лицензией MIT. См. файл [LICENSE](LICENSE) для деталей.

## ⚠️ Disclaimer

Это архивный проект 2020 года, предоставляется "как есть" без гарантий. Используйте на свой риск.

---

**Сделано с ❤️ для Discord сообщества**

*Если проект был полезен - поставьте ⭐ на GitHub!*
