# 📚 Google Sheets Database Library - Документация API

## 🚀 Быстрый старт

```javascript
// Инициализация базы данных
const db = SpreadsheetDB.Init('your-spreadsheet-id');

// Или использовать текущую таблицу
const db = SpreadsheetDB.Init(SpreadsheetApp.getActiveSpreadsheet());

// Работа с таблицей
const users = db.getTable('Users');
users.insertRow({name: 'John', age: 30});
```

---

## 📖 Содержание

1. [Инициализация](#инициализация)
2. [Методы Database (Init)](#методы-database)
3. [Методы TableContext](#методы-tablecontext)
4. [Работа с данными](#работа-с-данными)
5. [Фильтрация](#фильтрация)
6. [Работа со строками (RowContext)](#работа-со-строками)
7. [Метаданные](#метаданные)
8. [Примеры использования](#примеры-использования)

---

## Инициализация

### `Init(ssid)`

Создает подключение к Google Spreadsheet.

**Параметры:**
- `ssid` _(string | Spreadsheet)_ - ID таблицы или объект Spreadsheet

**Возвращает:** `Database` объект

```javascript
// По ID
const db = SpreadsheetDB.Init('1a2b3c4d5e6f7g8h9i0j');

// Текущая активная таблица
const db = SpreadsheetDB.Init(SpreadsheetApp.getActiveSpreadsheet());
```

---

## Методы Database

### `getSpreadsheet()`

Возвращает объект Spreadsheet.

```javascript
const spreadsheet = db.getSpreadsheet();
```

### `getUrl()`

Возвращает URL таблицы.

```javascript
const url = db.getUrl();
Logger.log(url); // https://docs.google.com/spreadsheets/d/...
```

### `getMetadata()`

Возвращает объект метаданных базы данных (Proxy).

```javascript
const meta = db.getMetadata();
meta.version = '1.0';
meta.createdAt = new Date();

Logger.log(meta.version); // '1.0'
```

### `createTable(name, columns)`

Создает новую таблицу (лист).

**Параметры:**
- `name` _(string)_ - название таблицы
- `columns` _(array, optional)_ - массив названий колонок

**Возвращает:** `TableContext`

```javascript
const users = db.createTable('Users', ['id', 'name', 'email', 'age']);

// Без колонок
const logs = db.createTable('Logs');
```

### `deleteTable(name)`

Удаляет таблицу.

```javascript
db.deleteTable('OldData');
```

### `getTable(name, createIfNotExists)`

Открывает существующую таблицу или создает новую.

**Параметры:**
- `name` _(string | number | undefined)_ - название таблицы, индекс или undefined для активной
- `createIfNotExists` _(boolean)_ - создать, если не существует (default: false)

**Возвращает:** `TableContext | null`

```javascript
// По имени
const users = db.getTable('Users');

// По индексу (первая таблица)
const first = db.getTable(0);

// Активная таблица
const active = db.getTable();

// Создать если не существует
const settings = db.getTable('Settings', true);
```

---

## Методы TableContext

### Свойства

#### `count`

Количество строк (без учета заголовка).

```javascript
const users = db.getTable('Users');
Logger.log(users.count); // 42
```

#### `self`

Доступ к нативному объекту Sheet.

```javascript
const sheet = users.self;
sheet.setTabColor('#FF0000');
```

---

### Управление таблицей

#### `activate()`

Активирует таблицу и перемещает её на первую позицию.

```javascript
users.activate();
```

#### `setName(name)`

Устанавливает название таблицы.

```javascript
users.setName('ActiveUsers');
```

#### `setColumns(columns)`

Устанавливает заголовки колонок.

**Параметры:**
- `columns` _(array)_ - массив названий колонок

```javascript
users.setColumns(['id', 'name', 'email', 'created_at']);
```

#### `insertColumn(title, position)`

Добавляет новую колонку.

**Параметры:**
- `title` _(string)_ - название колонки
- `position` _(number, optional)_ - позиция (по умолчанию в конец)

```javascript
users.insertColumn('phone'); // в конец
users.insertColumn('middleName', 3); // на 3-ю позицию
```

---

### Работа с данными

#### `insertRow(row)`

Добавляет строку в таблицу.

**Параметры:**
- `row` _(array | object)_ - данные строки

```javascript
// Объект (рекомендуется)
users.insertRow({
  name: 'John Doe',
  email: 'john@example.com',
  age: 30
});

// Массив (порядок как в заголовках)
users.insertRow(['John Doe', 'john@example.com', 30]);
```

#### `deleteRow(handler)`

Удаляет первую найденную строку.

**Параметры:**
- `handler` _(function)_ - функция-фильтр `(row, index) => boolean`

```javascript
// Удалить по ID
users.deleteRow(row => row.id === 5);

// Удалить первого пользователя старше 60
users.deleteRow(row => row.age > 60);
```

#### `deleteRows(handler)`

Удаляет все строки, соответствующие условию.

**Параметры:**
- `handler` _(function)_ - функция-фильтр `(row, index) => boolean`

```javascript
// Удалить всех неактивных пользователей
users.deleteRows(row => row.status === 'inactive');

// Удалить пользователей без email
users.deleteRows(row => !row.email);
```

---

### Получение данных

#### `getRows(handler, options)`

Возвращает массив строк.

**Параметры:**
- `handler` _(function, optional)_ - трансформирующая функция `(row, index) => any`
- `options` _(object, optional)_:
  - `limit` _(number)_ - лимит строк
  - `offset` _(number)_ - пропустить строк (может быть отрицательным)

**Возвращает:** `Array`

```javascript
// Все строки
const allUsers = users.getRows();

// С лимитом и смещением
const page2 = users.getRows({limit: 10, offset: 10});

// Последние 5 строк
const lastFive = users.getRows({limit: 5, offset: -5});

// С трансформацией
const names = users.getRows(row => row.name);

// Комбинация
const firstFiveNames = users.getRows(
  row => row.name,
  {limit: 5}
);
```

#### `each(handler)`

Перебирает все строки.

**Параметры:**
- `handler` _(function)_ - функция `(row, index) => void`

```javascript
users.each((row, index) => {
  Logger.log(`${index}: ${row.name}`);
});

// С изменением данных
users.each(row => {
  if (row.age < 18) {
    row.status = 'minor';
  }
});
```

#### `filter(handler)`

Фильтрует строки по условию.

**Параметры:**
- `handler` _(function)_ - функция `(row, index) => boolean`

**Возвращает:** `Array`

```javascript
// Взрослые пользователи
const adults = users.filter(row => row.age >= 18);

// С email gmail
const gmailUsers = users.filter(row => 
  row.email && row.email.includes('@gmail.com')
);

// Можно остановить итерацию, вернув undefined
let count = 0;
const first5Adults = users.filter(row => {
  if (count >= 5) return undefined; // остановить
  if (row.age >= 18) {
    count++;
    return true;
  }
  return false;
});
```

#### `find(handler)`

Находит первую строку по условию.

**Параметры:**
- `handler` _(function)_ - функция `(row, index) => boolean`

**Возвращает:** `RowContext | undefined`

```javascript
const user = users.find(row => row.id === 5);

if (user) {
  Logger.log(user.name);
}

// Первый админ
const admin = users.find(row => row.role === 'admin');
```

#### `some(handler)`

Проверяет, есть ли хотя бы одна строка, удовлетворяющая условию.

**Параметры:**
- `handler` _(function)_ - функция `(row, index) => boolean`

**Возвращает:** `boolean`

```javascript
const hasAdmins = users.some(row => row.role === 'admin');

if (!hasAdmins) {
  Logger.log('Нет администраторов!');
}

// Проверка на дубликаты email
const hasDuplicates = users.some((row, i) => 
  users.filter(r => r.email === row.email).length > 1
);
```

---

### Сортировка и порядок

#### `reverse()`

Инвертирует порядок обхода строк (с конца к началу).

```javascript
// Последние 10 пользователей (от новых к старым)
const recent = users.reverse().getRows({limit: 10});

// Вернуть обратно
users.reverse();

// Можно в цепочке
users.reverse().each(row => {
  Logger.log(row.name);
});
```

---

### Фильтрация

#### `filterCriteria(handler)`

Применяет встроенный фильтр Google Sheets к таблице.

**Параметры:**
- `handler` _(function)_ - функция с доступом к колонкам `(columns) => void`

```javascript
// Фильтр по возрасту
users.filterCriteria(col => {
  col.age.greaterOrEqual(18);
});

// Несколько условий
users.filterCriteria(col => {
  col.status.equal('active');
  col.age.between(18, 65);
  col.email.notEmpty();
});

// Сортировка
users.filterCriteria(col => {
  col.name.asc(); // по алфавиту
  col.created_at.desc(); // по убыванию даты
});
```

**Доступные методы фильтрации:**

##### Универсальные
```javascript
col.asc()                    // Сортировка по возрастанию
col.desc()                   // Сортировка по убыванию
col.equal(value)             // Равно значению
col.equal([val1, val2])      // Равно одному из значений
col.notEqual(value)          // Не равно
col.empty()                  // Пустая ячейка
col.notEmpty()               // Не пустая ячейка
```

##### Для чисел
```javascript
col.less(10)                 // Меньше
col.lessOrEqual(10)          // Меньше или равно
col.greater(10)              // Больше
col.greaterOrEqual(10)       // Больше или равно
col.between(10, 20)          // Между (включительно)
col.notBetween(10, 20)       // Не между
```

##### Для текста
```javascript
col.contains('text')         // Содержит текст
col.notContains('text')      // Не содержит текст
col.startsWith('A')          // Начинается с
col.endsWith('.com')         // Заканчивается на
```

#### `removeFilterCriteria(...columns)`

Удаляет фильтр с указанных колонок или полностью.

```javascript
// Удалить фильтр с конкретных колонок
users.removeFilterCriteria('age', 'status');

// Удалить все фильтры
users.removeFilterCriteria();
```

---

### Метаданные

#### `getMetadata()`

Возвращает объект метаданных таблицы (Proxy).

```javascript
const meta = users.getMetadata();

// Запись
meta.lastUpdate = new Date();
meta.version = 2;

// Чтение
Logger.log(meta.version); // 2

// Получить все метаданные
Logger.log(meta.target);

// Очистить все
meta.clear();

// Заменить полностью
meta.set({newData: 'value'});
```

---

## Работа со строками

### RowContext

Объект строки (Proxy) с доступом к ячейкам по имени колонки.

### Чтение данных

```javascript
users.each(row => {
  Logger.log(row.name);    // значение колонки 'name'
  Logger.log(row.email);   // значение колонки 'email'
  Logger.log(row.age);     // значение колонки 'age'
});
```

### Запись данных

```javascript
users.each(row => {
  // Изменить значение
  row.status = 'active';
  
  // Установить дату
  row.updated_at = new Date();
  
  // Числовое значение
  row.loginCount = (row.loginCount || 0) + 1;
});
```

### Списки (Data Validation)

```javascript
users.each(row => {
  // Установить выпадающий список
  row.status = ['active', 'inactive', 'pending'];
  
  // Теперь в ячейке будет список для выбора
});
```

### Формулы (ссылки на ячейки)

```javascript
const orders = db.getTable('Orders');
const users = db.getTable('Users');

orders.each(order => {
  // Получить ссылку на ячейку для формулы
  const userIdRef = order['=userId']; // вернёт "Orders!A5"
  
  // Можно использовать в формулах
  order.userName = `=VLOOKUP(${userIdRef}, Users!A:B, 2, FALSE)`;
});
```

### Специальные методы

#### `getRowRange()`

Возвращает Range всей строки.

```javascript
const user = users.find(row => row.id === 5);
const range = user.getRowRange();

// Можно применить форматирование
range.setBackground('#FFFFCC');
range.setFontWeight('bold');
```

#### `getCellRange(cell)`

Возвращает Range конкретной ячейки.

**Параметры:**
- `cell` _(string | number)_ - название колонки или индекс

```javascript
const user = users.find(row => row.id === 5);

// По имени колонки
const emailCell = user.getCellRange('email');
emailCell.setBackground('#FF0000');

// По индексу
const firstCell = user.getCellRange(1);
```

---

## Примеры использования

### Пример 1: CRUD операции

```javascript
const db = SpreadsheetDB.Init(SpreadsheetApp.getActiveSpreadsheet());
const users = db.getTable('Users', true);

// Создание структуры
users.setColumns(['id', 'name', 'email', 'age', 'status', 'created_at']);

// CREATE
function createUser(name, email, age) {
  users.insertRow({
    id: users.count + 1,
    name: name,
    email: email,
    age: age,
    status: 'active',
    created_at: new Date()
  });
}

// READ
function getUser(id) {
  return users.find(row => row.id === id);
}

function getAllActiveUsers() {
  return users.filter(row => row.status === 'active');
}

// UPDATE
function updateUserEmail(id, newEmail) {
  const user = users.find(row => row.id === id);
  if (user) {
    user.email = newEmail;
    user.updated_at = new Date();
  }
}

// DELETE
function deleteUser(id) {
  users.deleteRow(row => row.id === id);
}

// Использование
createUser('John Doe', 'john@example.com', 30);
createUser('Jane Smith', 'jane@example.com', 25);

const user = getUser(1);
Logger.log(user.name); // John Doe

updateUserEmail(1, 'newemail@example.com');

deleteUser(2);
```

### Пример 2: Отчеты и статистика

```javascript
const db = SpreadsheetDB.Init('your-spreadsheet-id');
const orders = db.getTable('Orders');

// Общая статистика
function getOrdersReport() {
  let totalOrders = 0;
  let totalAmount = 0;
  let completedOrders = 0;
  
  orders.each(row => {
    totalOrders++;
    totalAmount += row.amount || 0;
    if (row.status === 'completed') {
      completedOrders++;
    }
  });
  
  return {
    total: totalOrders,
    amount: totalAmount,
    completed: completedOrders,
    avgAmount: totalAmount / totalOrders
  };
}

// Топ клиентов
function getTopCustomers(limit = 10) {
  const customers = {};
  
  orders.each(row => {
    const customerId = row.customerId;
    if (!customers[customerId]) {
      customers[customerId] = {
        id: customerId,
        name: row.customerName,
        totalAmount: 0,
        ordersCount: 0
      };
    }
    customers[customerId].totalAmount += row.amount || 0;
    customers[customerId].ordersCount++;
  });
  
  return Object.values(customers)
    .sort((a, b) => b.totalAmount - a.totalAmount)
    .slice(0, limit);
}

const report = getOrdersReport();
Logger.log(`Всего заказов: ${report.total}`);
Logger.log(`На сумму: ${report.amount}`);

const topCustomers = getTopCustomers(5);
Logger.log('Топ 5 клиентов:', topCustomers);
```

### Пример 3: Пакетная обработка

```javascript
const db = SpreadsheetDB.Init(SpreadsheetApp.getActiveSpreadsheet());
const products = db.getTable('Products');

// Обновление цен со скидкой
function applyDiscount(category, discountPercent) {
  let updatedCount = 0;
  
  products.each(row => {
    if (row.category === category) {
      const oldPrice = row.price;
      const newPrice = oldPrice * (1 - discountPercent / 100);
      row.price = newPrice;
      row.oldPrice = oldPrice;
      row.discount = discountPercent;
      updatedCount++;
    }
  });
  
  Logger.log(`Обновлено ${updatedCount} товаров`);
}

// Архивирование старых записей
function archiveOldProducts(daysOld) {
  const archive = db.getTable('Archive', true);
  const cutoffDate = new Date();
  cutoffDate.setDate(cutoffDate.getDate() - daysOld);
  
  const toArchive = products.filter(row => {
    return new Date(row.created_at) < cutoffDate;
  });
  
  toArchive.forEach(row => {
    archive.insertRow(row);
  });
  
  products.deleteRows(row => {
    return new Date(row.created_at) < cutoffDate;
  });
  
  Logger.log(`Архивировано ${toArchive.length} товаров`);
}

applyDiscount('Electronics', 15);
archiveOldProducts(365);
```

### Пример 4: Работа с фильтрами

```javascript
const db = SpreadsheetDB.Init(SpreadsheetApp.getActiveSpreadsheet());
const employees = db.getTable('Employees');

// Показать только активных сотрудников старше 25 лет
function showActiveAdults() {
  employees.filterCriteria(col => {
    col.status.equal('active');
    col.age.greaterOrEqual(25);
    col.department.notEmpty();
  });
}

// Сортировка по имени и зарплате
function sortBySalary() {
  employees.filterCriteria(col => {
    col.salary.desc(); // сначала самые высокие зарплаты
    col.name.asc();    // затем по имени
  });
}

// Показать только IT отдел
function showITDepartment() {
  employees.filterCriteria(col => {
    col.department.equal(['IT', 'Development', 'DevOps']);
  });
}

// Убрать фильтры
function clearFilters() {
  employees.removeFilterCriteria();
}

// Программный доступ с учетом фильтра
showActiveAdults();
const filtered = employees.getRows();
Logger.log(`Отфильтровано: ${filtered.length} сотрудников`);
```

### Пример 5: Валидация и очистка данных

```javascript
const db = SpreadsheetDB.Init(SpreadsheetApp.getActiveSpreadsheet());
const contacts = db.getTable('Contacts');

// Очистка и валидация email
function cleanupEmails() {
  let fixed = 0;
  let invalid = 0;
  
  contacts.each(row => {
    let email = row.email;
    
    if (!email) {
      row.validation_status = 'No email';
      invalid++;
      return;
    }
    
    // Убрать пробелы
    email = email.trim().toLowerCase();
    
    // Проверить формат
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (!emailRegex.test(email)) {
      row.validation_status = 'Invalid format';
      invalid++;
      return;
    }
    
    // Обновить если изменился
    if (email !== row.email) {
      row.email = email;
      fixed++;
    }
    
    row.validation_status = 'Valid';
  });
  
  Logger.log(`Исправлено: ${fixed}, Невалидных: ${invalid}`);
}

// Удаление дубликатов
function removeDuplicates() {
  const seen = new Set();
  let removed = 0;
  
  contacts.deleteRows(row => {
    const email = row.email;
    if (!email) return false;
    
    if (seen.has(email)) {
      removed++;
      return true; // удалить дубликат
    }
    
    seen.add(email);
    return false; // оставить первый экземпляр
  });
  
  Logger.log(`Удалено дубликатов: ${removed}`);
}

cleanupEmails();
removeDuplicates();
```

### Пример 6: Связь между таблицами

```javascript
const db = SpreadsheetDB.Init(SpreadsheetApp.getActiveSpreadsheet());
const users = db.getTable('Users');
const orders = db.getTable('Orders');

// Подсчет заказов для каждого пользователя
function updateOrderCounts() {
  users.each(user => {
    const userId = user.id;
    let orderCount = 0;
    let totalAmount = 0;
    
    orders.each(order => {
      if (order.userId === userId) {
        orderCount++;
        totalAmount += order.amount || 0;
      }
    });
    
    user.orderCount = orderCount;
    user.totalSpent = totalAmount;
  });
}

// Добавить имя пользователя в заказы (денормализация)
function denormalizeUserNames() {
  orders.each(order => {
    const user = users.find(u => u.id === order.userId);
    if (user) {
      order.userName = user.name;
      order.userEmail = user.email;
    }
  });
}

updateOrderCounts();
denormalizeUserNames();
```

### Пример 7: Работа с метаданными

```javascript
const db = SpreadsheetDB.Init(SpreadsheetApp.getActiveSpreadsheet());
const data = db.getTable('Data');

// Сохранение информации о последнем обновлении
function trackUpdate() {
  const meta = data.getMetadata();
  meta.lastUpdate = new Date().toISOString();
  meta.updatedBy = Session.getActiveUser().getEmail();
  meta.updateCount = (meta.updateCount || 0) + 1;
  
  Logger.log(`Обновление #${meta.updateCount} от ${meta.updatedBy}`);
}

// Версионирование структуры
function migrateToV2() {
  const meta = data.getMetadata();
  
  if (meta.schemaVersion >= 2) {
    Logger.log('Already at version 2');
    return;
  }
  
  // Добавить новую колонку
  data.insertColumn('newField');
  
  // Обновить версию
  meta.schemaVersion = 2;
  meta.migratedAt = new Date().toISOString();
  
  Logger.log('Migrated to version 2');
}

// Конфигурация таблицы
function saveTableConfig() {
  const meta = data.getMetadata();
  meta.config = {
    autoBackup: true,
    backupInterval: 24 * 60 * 60 * 1000, // 24 часа
    maxRows: 10000,
    enableValidation: true
  };
}

function getTableConfig() {
  const meta = data.getMetadata();
  return meta.config || {};
}

trackUpdate();
migrateToV2();
saveTableConfig();
```

---

## ⚠️ Важные замечания

1. **Производительность**: Избегайте частых вызовов `insertRow` в циклах. Лучше накопить данные и вставить пакетом.

2. **Фильтры**: После применения `filterCriteria()` методы `getRows()`, `each()`, `filter()` учитывают только видимые строки.

3. **Реверс**: Метод `reverse()` меняет порядок обхода для всех последующих операций. Не забудьте вызвать его снова, чтобы вернуть обычный порядок.

4. **Метаданные**: Сохраняются в Developer Metadata таблицы и доступны только через API библиотеки.

5. **Прокси объекты**: RowContext и Metadata используют Proxy - изменения применяются сразу к таблице.

6. **Удаление строк**: `deleteRows` теперь корректно удаляет строки в обратном порядке, чтобы не сбивать индексы.

---

## 🎯 Советы по использованию

### Производительность

```javascript
// ❌ Медленно
for (let i = 0; i < 1000; i++) {
  users.insertRow({name: `User ${i}`});
}

// ✅ Быстрее
const rows = [];
for (let i = 0; i < 1000; i++) {
  rows.push({name: `User ${i}`});
}
// Вставьте пакетом используя нативный API
const sheet = users.self;
// ... batch insert
```

### Безопасность

```javascript
// Проверяйте существование данных
const user = users.find(row => row.id === userId);
if (!user) {
  Logger.log('User not found');
  return;
}

// Валидация перед вставкой
function createUser(data) {
  if (!data.name || !data.email) {
    throw new Error('Name and email are required');
  }
  
  // Проверка на дубликаты
  const exists = users.some(row => row.email === data.email);
  if (exists) {
    throw new Error('Email already exists');
  }
  
  users.insertRow(data);
}
```

### Читаемость

```javascript
// Используйте цепочки методов
db.getTable('Products')
  .reverse()
  .getRows({limit: 10})
  .forEach(product => {
    Logger.log(product.name);
  });

// Разделяйте логику на функции
function getActiveUsers() {
  return users.filter(row => row.status === 'active');
}

function getAdminUsers() {
  return users.filter(row => row.role === 'admin');
}
```

---

## 🐛 Известные ограничения

1. Нет встроенной поддержки транзакций
2. Нет автоматического кэширования данных
3. Нет JOIN между таблицами (нужно делать вручную)
4. Нет агрегатных функций (SUM, AVG, COUNT нужно считать вручную)
5. Batch операции нужно реализовывать через нативный API

