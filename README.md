# Школьная библиотека

Веб-система для работы школьного библиотекаря: учёт книжного фонда, выдача и возврат книг, поиск учеников, контроль должников и история операций.

Приложение создано на React, Vite, Tailwind CSS и Firebase.

## Возможности

- авторизация библиотекаря через Firebase Authentication;
- каталог книг с поиском, фильтрацией, добавлением, редактированием и удалением;
- выдача книги ученику из справочника или вручную;
- настройка срока возврата книги;
- возврат книг с автоматическим обновлением доступного количества экземпляров;
- список текущих выдач и просроченных книг;
- история всех выдач;
- обновление списка выдач в реальном времени через Firestore;
- адаптивный интерфейс для компьютера и планшета.

## Стек

- React 18
- Vite
- React Router
- Tailwind CSS
- Firebase Authentication
- Cloud Firestore
- lucide-react

## Требования

- Node.js 18 или новее;
- npm;
- проект Firebase с включёнными Authentication и Cloud Firestore.

Проверить версии можно командами:

```bash
node --version
npm --version
```

## Установка

1. Скачайте репозиторий и перейдите в папку проекта:

   ```bash
   git clone <URL_РЕПОЗИТОРИЯ>
   cd lybrary-system-web
   ```

2. Установите зависимости:

   ```bash
   npm install
   ```

3. Создайте файл `.env` на основе `.env.example`:

   ```bash
   cp .env.example .env
   ```

4. Заполните `.env` данными веб-приложения Firebase:

   ```env
   VITE_FIREBASE_API_KEY=...
   VITE_FIREBASE_AUTH_DOMAIN=...
   VITE_FIREBASE_PROJECT_ID=...
   VITE_FIREBASE_STORAGE_BUCKET=...
   VITE_FIREBASE_MESSAGING_SENDER_ID=...
   VITE_FIREBASE_APP_ID=...
   ```

   Эти значения находятся в Firebase Console: **Project settings → Your apps → Web app → SDK setup and configuration**.

5. Запустите проект в режиме разработки:

   ```bash
   npm run dev
   ```

   После запуска откройте адрес, который покажет Vite, обычно `http://localhost:5173`.

## Настройка Firebase

### Authentication

В Firebase Console откройте **Authentication → Sign-in method** и включите провайдер **Email/Password**.

Создайте пользователя библиотекаря в разделе **Authentication → Users**.

В приложении можно вводить как полный email, так и короткий логин. Если введён логин без `@`, приложение автоматически использует адрес в формате:

```text
логин@schoollib.local
```

Например, логин `admin` соответствует email `admin@schoollib.local`.

### Cloud Firestore

Создайте базу Cloud Firestore и опубликуйте правила из файла `firestore.rules`.

Приложение использует следующие коллекции:

#### `books`

```json
{
  "bookId": "BK-001",
  "title": "Название книги",
  "author": "Автор",
  "category": "Художественная литература",
  "totalCopies": 3,
  "availableCopies": 2,
  "isAvailable": true,
  "createdAt": "2025-01-01T00:00:00.000Z"
}
```

#### `students_directory`

```json
{
  "fullName": "Иванов Иван Иванович",
  "class": "9-А"
}
```

#### `loans`

Записи выдач создаются приложением автоматически. В них хранятся книга, ученик, дата выдачи, срок возврата, дата возврата и статус `isActive`.

#### `users` или `librarians`

Дополнительные данные пользователя могут храниться в одной из коллекций:

```json
{
  "fullName": "Библиотекарь",
  "email": "admin@schoollib.local",
  "role": "librarian"
}
```

Поддерживаемые роли в правилах Firestore: `admin`, `librarian`, `student`.

> Не добавляйте секретные ключи и файл `.env` в Git. Переменные с префиксом `VITE_` доступны в клиентском приложении, поэтому права доступа должны ограничиваться правилами Firestore и настройками Firebase Authentication.

## Команды

```bash
# Запуск dev-сервера
npm run dev

# Проверка production-сборки
npm run build

# Локальный просмотр production-сборки
npm run preview
```

## Деплой на Vercel

1. Импортируйте репозиторий в Vercel.
2. В настройках проекта добавьте все переменные из `.env` в разделе **Settings → Environment Variables**.
3. Используйте стандартные настройки Vite:
   - Build command: `npm run build`
   - Output directory: `dist`
4. Файл `vercel.json` уже содержит rewrite на `index.html`, поэтому маршрутизация React Router будет работать после обновления страницы.

## Структура проекта

```text
src/
├── components/       # Navbar и защита приватных маршрутов
├── contexts/         # Контекст авторизации
├── firebase/         # Инициализация Firebase
├── pages/            # Страницы входа и кабинета библиотекаря
├── App.jsx           # Маршрутизация приложения
├── index.css         # Глобальные стили
└── main.jsx          # Точка входа

firestore.rules       # Правила доступа Firestore
vercel.json           # Настройки маршрутизации для Vercel
```

## Безопасность

- не публикуйте `.env` и значения Firebase-конфигурации вместе с паролями;
- обязательно используйте правила из `firestore.rules` или адаптируйте их под свою структуру ролей;
- выдавайте доступ к базе только авторизованным пользователям;
- для production-проекта настройте ограничения доменов и пользователей в Firebase Console.

## Лицензия

Лицензия в проекте пока не указана. Перед публичным распространением добавьте подходящую лицензию, например MIT.
