# Проект сайта с использованием стека MEVN
## Использование
### Вам понадобятся

Git: https://git-scm.com/download/

NodeJS и NPM: https://nodejs.org/en/download/

MongoDB: https://www.mongodb.com/download-center#community

### Установка

```batch
mkdir website
cd website
git clone https://github.com/Kinrany/website.git
npm install
mkdir ./data/db
```

### Запуск

```batch
<MongoDB installation path>/bin/mongod --dbpath ./data/db --nojournal
node server.js
```

> Для удобства запуска MongoDB на Windows есть скрипт `mongodb_start.bat`.
> Для его использования нужно добавить `<MongoDB installation path>/bin/` в PATH. (Например, с помощью [PathEditor](https://patheditor2.codeplex.com/)).
