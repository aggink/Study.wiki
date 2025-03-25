# 📜 Оглавление  

1. [📌 Общие принципы](#общие-принципы)  
2. [🔹 Наименование классов (PascalCase)](#наименование-классов-pascalcase)  
3. [🔹 Наименование интерфейсов (PascalCase + префикс I)](#наименование-интерфейсов-pascalcase--префикс-i)  
4. [🔹 Наименование методов (PascalCase)](#наименование-методов-pascalcase)  
5. [🔹 Наименование свойств (PascalCase)](#наименование-свойств-pascalcase)  
6. [🔹 Наименование переменных и параметров (camelCase)](#наименование-переменных-и-параметров-camelcase)  
7. [🔹 Наименование констант (PascalCase или SCREAMING_SNAKE_CASE)](#наименование-констант-pascalcase-или-screaming_snake_case)  
8. [🔹 Наименование полей класса (camelCase, с _ для приватных)](#наименование-полей-класса-camelcase-с--для-приватных)  

<h2 id="правила">📌 Общие принципы</h2>

- Имена должны быть **осмысленными** и **читаемыми**.  
- Используется **английский язык**.  
- Придерживаться **стиля PascalCase или camelCase** в зависимости от типа сущности.  
- Избегать сокращений, если они не являются общепринятыми.  
- Следовать принятым **код-стандартам** в команде или проекте.  

---
 
<h2 id="наименование-классов-pascalcase">🔹 Наименование классов (`PascalCase`)</h2>

- Имена классов должны быть **существительными**.  
- Используется стиль `PascalCase`.  
- Не добавлять префиксы (`C` перед именем класса не требуется).  

### ✅ **Примеры:**  

```csharp
public class UserProfile { }
public class OrderProcessor { }
```

### 🚫 Плохие примеры:

```csharp
public class userprofile { }  // Не использует PascalCase
public class COrderProcessor { }  // Лишний префикс "C"
```

---

<h2 id="наименование-интерфейсов-pascalcase--префикс-i">🔹 Наименование интерфейсов (`PascalCase` + префикс `I`)</h2> 

### 📌 Основные правила  

- Интерфейсы именуются в стиле **`PascalCase`**.  
- Обязательное добавление префикса **`I`** (от слова "Interface"), чтобы отличать их от классов.  
- Название интерфейса должно описывать **поведение или контракт**, а не реализацию.  
- Не использовать в названии слова **"Interface"**, так как префикс `I` уже указывает на это.  

### ✅ Хорошие примеры  

```csharp
public interface IRepository { }  // Репозиторий данных  
public interface IUserService { }  // Сервис работы с пользователями  
public interface ILogger { }  // Логирование  
```

### 🚫 Плохие примеры

```csharp
public interface repository { }  // Не PascalCase  
public interface ServiceUser { }  // Отсутствует префикс "I"  
public interface IUserInterface { }  // Лишнее слово "Interface"  
public interface IDoSomething { }  // Неясное название   
```

### 🎯 Рекомендации

- Если интерфейс описывает возможность или поведение, используйте прилагательные:
```csharp
public interface IDisposable { }  // Объект, который можно удалить  
public interface ICloneable { }  // Объект, который можно клонировать 
```

- Если интерфейс описывает контракт, используйте существительные:
```csharp
public interface ISerializer { }  // Контракт сериализатора  
public interface IDataProvider { }  // Контракт источника данных    
```

---

<h2 id="наименование-методов-pascalcase">🔹 Наименование методов (`PascalCase`)</h2>

### 📌 Основные правила  

- Методы именуются в **PascalCase** (первый символ каждого слова — заглавный).  
- Название метода должно быть **глаголом** или **содержать глагол**, так как метод выполняет действие.  
- Имя должно быть **понятным и осмысленным**, отражая, что именно делает метод.  
- Следует избегать сокращений, если они не являются общеупотребительными.  
- Методы, возвращающие **логическое значение**, должны начинаться с `Is`, `Has`, `Can`, `Should` и т. д.  

### ✅ Хорошие примеры  

```csharp
public void SaveChanges() { }  // Метод сохраняет изменения  
public string GetUserName(int userId) { }  // Метод получает имя пользователя  
public bool IsValidEmail(string email) { }  // Метод проверяет валидность email  
public List<Order> LoadOrders() { }  // Метод загружает список заказов  
```

### 🚫 Плохие примеры

```csharp
public void save_changes() { }  // Используется snake_case вместо PascalCase  
public string userNameGet(int id) { }  // Неестественный порядок слов  
public bool CheckValidEmail(string email) { }  // Лучше использовать "IsValidEmail"  
public void DoProcess() { }  // Неясное название метода  
```

### 🎯 Рекомендации

- Используйте ясные и понятные глаголы в названии:
```csharp
public void SendMessage(string text) { }  // Отправить сообщение  
public void UpdateProfile(string name) { }  // Обновить профиль  
public int CalculateSum(int a, int b) { }  // Рассчитать сумму  
```

- Если метод возвращает логическое значение, начинайте с Is, Has, Can, Should:
```csharp
public bool IsUserAdmin() { }  
public bool HasAccessRights() { }  
public bool CanExecuteTask() { }  
```

- Если метод выполняет долговременную операцию, можно добавить Async в конце:
```csharp
public async Task<bool> SendEmailAsync(string email) { }  
public async Task<List<Product>> FetchProductsAsync() { }  
```

---

<h2 id="наименование-свойств-pascalcase">🔹 Наименование свойств (`PascalCase`)</h2>

### 📌 Основные правила  

- Свойства именуются в **PascalCase** (каждое слово с заглавной буквы).  
- Название свойства должно быть **существительным** или **прилагательным**, так как оно описывает состояние объекта.  
- Избегайте префиксов (`_`, `m_`, `s_` и т. д.), так как они зарезервированы для полей.  
- Свойства **не должны** содержать глаголы, за исключением `Is`, `Has`, `Can`, если свойство возвращает `bool`.  

### ✅ Хорошие примеры 
 
```csharp
public string FirstName { get; set; }  // Имя  
public int Age { get; set; }  // Возраст  
public DateTime CreatedAt { get; set; }  // Дата создания  
public bool IsActive { get; set; }  // Флаг активности  
public decimal TotalAmount { get; set; }  // Общая сумма 
```

### 🚫 Плохие примеры 

```csharp
public string firstName { get; set; }  // Не PascalCase  
public int age_in_years { get; set; }  // Не следует использовать snake_case  
public string GetUserName { get; set; }  // Свойство не должно содержать глаголы  
public bool Active { get; set; }  // Лучше "IsActive" для логических значений  
```

### 🎯 Рекомендации 

- Используйте существительные или прилагательные:
```csharp
public string Address { get; set; }  
public int OrderCount { get; set; }  
public DateTime LastLoginDate { get; set; }    
```

- Для булевых свойств используйте Is, Has, Can и т. д.:
```csharp
public bool IsDeleted { get; set; }  
public bool HasAccess { get; set; }  
public bool CanEdit { get; set; }  
```

---

<h2 id="наименование-переменных-и-параметров-camelcase">🔹 Наименование переменных и параметров (`camelCase`)</h2>

### 📌 Основные правила  

- Переменные и параметры именуются в **camelCase** (первое слово с маленькой буквы, последующие — с заглавной).  
- Название переменной или параметра должно быть **осмысленным** и отражать его назначение.  
- Не используйте сокращения, если они не являются общеупотребительными.  
- Переменные должны быть **существительными** или **прилагательными** (если описывают состояние).  
- Для булевых переменных используйте `is`, `has`, `can` и т. д.  
- Глобальные переменные **не** должны использовать префиксы (`g_`, `m_` и т. д.).  

### ✅ Хорошие примеры  

```csharp
int userAge = 25;  // Возраст пользователя  
string firstName = "Иван";  // Имя  
bool isUserAdmin = true;  // Логическое значение  
decimal totalPrice = 100.50m;  // Итоговая сумма  
List<string> userRoles = new();  // Список ролей  

public void ProcessOrder(int orderId, string customerName)
{
    // Использование параметров
}
```

### 🚫 Плохие примеры

```csharp
int UserAge = 25;  // PascalCase вместо camelCase  
string FN = "Иван";  // Неочевидное сокращение  
bool Active = true;  // Не ясно, что обозначает переменная  
decimal tp = 100.50m;  // Неочевидное сокращение  
List<string> roles_lst = new();  // Лишний постфикс "_lst" 

public void ProcessOrder(int OrderID, string CustomerName) 
{
    // Использование PascalCase вместо camelCase для параметров
}  
```

### 🎯 Рекомендации

- Используйте осмысленные имена:
```csharp
string emailAddress = "user@example.com";  
int maxRetryCount = 3;  
DateTime orderDate = DateTime.UtcNow;  
```

- Для булевых переменных используйте is, has, can:
```csharp
bool isVerified = false;  
bool hasAccess = true;  
bool canEdit = true;  
```

- Для списков и коллекций используйте множественное число:
```csharp
List<string> userNames = new();  
Dictionary<int, string> userDictionary = new();
```

---

<h2 id="наименование-констант-pascalcase-или-screaming_snake_case">🔹 Наименование констант (`PascalCase` или `SCREAMING_SNAKE_CASE`)</h2>

### 📌 Основные правила  

- Константы могут именоваться в **PascalCase** или **SCREAMING_SNAKE_CASE** (в зависимости от соглашений в команде).  
- Название должно быть **осмысленным**, отражать суть значения и не содержать сокращений.  
- Если константа связана с настройками приложения, её можно оформить в `SCREAMING_SNAKE_CASE`.  
- Константы объявляются с модификатором `const` или `readonly static`.  

### ✅ Хорошие примеры  

```csharp
public const int MaxRetryAttempts = 5;  // PascalCase  
public const string DefaultUserRole = "User";  // PascalCase  
public const double Pi = 3.1415926535;  // PascalCase  

public const int MAX_CONNECTIONS = 100;  // SCREAMING_SNAKE_CASE  
public const string API_URL = "https://api.example.com";  // SCREAMING_SNAKE_CASE  
```

### 🚫 Плохие примеры

```csharp
public const int maxretryattempts = 5;  // Не PascalCase  
public const string defaultuserrole = "User";  // Не PascalCase  
public const double pI = 3.1415926535;  // Ошибочное смешение регистров  

public const int max_connections = 100;  // Не SCREAMING_SNAKE_CASE  
public const string apiurl = "https://api.example.com";  // Неправильное форматирование
```

### 🎯 Рекомендации

- Используйте PascalCase для констант, относящихся к логике приложения:
```csharp
public const int MaxItemsPerPage = 50;  
public const string DefaultLanguage = "en";  
```

- Используйте SCREAMING_SNAKE_CASE для глобальных настроек и конфигураций:
```csharp
public const string DATABASE_CONNECTION_STRING = "Server=127.0.0.1;Database=AppDb;";  
public const int MAX_THREAD_COUNT = 10;  
```

---

<h2 id="наименование-полей-класса-camelcase-с--для-приватных">🔹 Наименование полей класса (`camelCase`, с `_` для приватных)</h2>

### 📌 Основные правила  

- Поля класса именуются в **camelCase**.  
- **Приватные поля** должны начинаться с `_` (подчёркивания).  
- **Публичные и защищённые поля** использовать **не рекомендуется** — вместо них лучше использовать свойства.  
- Название должно быть **осмысленным** и отражать назначение переменной.  
- Для булевых полей используйте `is`, `has`, `can`.  

### ✅ Хорошие примеры
  
```csharp
public class User
{
    private string _firstName;  // Приватное поле (camelCase с _)
    private int _age;  // Приватное поле (camelCase с _)
    private bool _isAdmin;  // Приватное булево поле

    protected string lastName;  // Защищённое поле (не рекомендуется)
    public int somePublicField;  // Публичное поле (не рекомендуется)
}
```

### 🚫 Плохие примеры
  
```csharp
public class User
{
    private string firstName;  // Нет префикса `_`
    private int Age;  // PascalCase вместо camelCase
    private bool IsAdmin;  // PascalCase вместо camelCase

    public string _publicField;  // Публичное поле с `_`
    public int PublicField;  // Публичное поле (не рекомендуется)
}
```

### 🎯 Рекомендации

- Всегда используйте _ для приватных полей:
```csharp
private string _email;
private int _retryCount;
```

- Используйте свойства (public int Age { get; set; }) вместо публичных полей.

- Для булевых полей используйте is, has, can:
```csharp
private bool _isVerified;
private bool _hasAccess;
private bool _canEdit;
```