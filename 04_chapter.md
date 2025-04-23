# Часть 4: Контекстные Абстракции (Implicits 2.0)

Суть концепции: есть параметры, которые мы не хотим передавать явно в каждой функции (конфигурации, транзакции, контекст выполнения, способы сортировки). Мы хотим, чтобы компилятор сам нашел подходящее значение в области видимости и подставил его.

### 4.1. Given и Using (DI на уровне компилятора)

#### 1\. `given` (Провайдер)

Ключевое слово `given` определяет значение, которое будет использоваться как "каноническое" для данного типа в текущей области видимости.

```scala
// Мы говорим: "Если кто-то попросит String в контексте, дай ему это"
given defaultGreeting: String = "Hello, Context!"

// Имя 'defaultGreeting' можно опустить, если оно не нужно явно
given Int = 10 
```

#### 2\. `using` (Потребитель)

Ключевое слово `using` в списке параметров функции означает: "Не заставляй пользователя писать этот аргумент. Найди подходящий `given` сам".

```scala
// Функция требует, чтобы в контексте была строка
def greet(name: String)(using greeting: String): Unit =
  println(s"$greeting, $name")

// Использование:

// Вариант А (Магия): 
// Компилятор видит 'given defaultGreeting' выше и подставляет его скрыто.
greet("Bob") // Выведет: Hello, Context!, Bob

// Вариант Б (Явная передача):
// Можно передать аргумент явно, перекрыв неявный поиск.
greet("Alice")(using "Hi") // Выведет: Hi, Alice
```

**Аналогия с Spring:**

  * `given` — это `@Bean`.
  * `using` — это `@Autowired` в конструкторе.
  * Разница: Spring падает в Runtime, если бин не найден. Scala не скомпилируется (Compile-time safety).

-----

### 4.2. Extension Methods (Методы расширения)

В Java вы создаете `StringUtils` со статическими методами (`StringUtils.capitalize(str)`).
В Scala вы добавляете метод прямо в класс `String`, даже если он финальный и чужой (из JDK).

```scala
// Расширяем класс String
extension (s: String)
  def isEmail: Boolean = s.contains("@")
  def makePolite: String = s + ", please"

// Использование
val mail = "bob@test.com"

// Выглядит как родной метод!
if mail.isEmail then
  println(mail.makePolite) 
```

*Под капотом это превращается в статический вызов, но синтаксически это ООП.*

-----

### 4.3. Паттерн Type Class (Тайпклассы)

Это "Святой Грааль" Scala-разработки. Тайпклассы объединяют `given` и `extension methods`, чтобы реализовать **Ad-hoc полиморфизм**.

**Проблема:** У нас есть интерфейс `JsonSerializer`. Мы хотим научить стандартный `java.time.Instant` сериализоваться в JSON.

  * **Java (Наследование):** Невозможно. Мы не можем заставить `Instant` имплементировать наш интерфейс `JsonSerializer`, так как класс `Instant` написан не нами. Мы вынуждены писать адаптеры.
  * **Scala (Type Class):** Мы создаем реализацию *отдельно* от класса и подаем её через контекст.

[]

```scala
// 1. Сам Тайпкласс (Интерфейс поведения)
trait JsonSerializer[T]:
  def toJson(value: T): String

// 2. Extension method, который "активирует" поведение для любого T,
// для которого найдется JsonSerializer
extension [T](value: T)(using serializer: JsonSerializer[T])
  def toJson: String = serializer.toJson(value)

// 3. Реализация для Int (Given instance)
given JsonSerializer[Int] with
  def toJson(value: Int): String = value.toString

// 4. Реализация для String
given JsonSerializer[String] with
  def toJson(value: String): String = s"\"$value\""

// 5. Реализация для нашего класса User
case class User(name: String)
given JsonSerializer[User] with
  def toJson(u: User): String = s"{name: ${u.name}}"

// ИСПОЛЬЗОВАНИЕ:
val i = 123
val s = "hello"
val u = User("Bob")

// Магия: метод toJson появился у всех этих типов!
println(i.toJson) 
println(s.toJson)
println(u.toJson)

// println(true.toJson) // ОШИБКА КОМПИЛЯЦИИ: No given instance of JsonSerializer[Boolean] was found.
```

Это позволяет добавлять поведение к классам **без изменения их исходного кода**.

**Context Bounds (Синтаксический сахар):**
Вместо `(using serializer: JsonSerializer[T])` можно писать короче:

```scala
// T : JsonSerializer означает "Для типа T должен существовать given JsonSerializer"
def printJson[T : JsonSerializer](obj: T): Unit =
  println(obj.toJson)
```

-----

### 4.4. Scala 2 Legacy (Словарь переводчика)

Вы будете встречать старый код. Вот как переводить понятия:

| Концепция         | Scala 2 (Old)                           | Scala 3 (New)                   |
| :---------------- | :-------------------------------------- | :------------------------------ |
| Неявное значение  | `implicit val x = ...`                  | `given x: T = ...`              |
| Неявный параметр  | `(implicit x: T)`                       | `(using x: T)`                  |
| Метод расширения  | `implicit class Ops(x: T) { ... }`      | `extension (x: T) ...`          |
| Конвертация типов | `implicit def strToInt(s: String): Int` | `given Conversion[String, Int]` |

**Совет:** Если видите слово `implicit` в новом коде Scala 3 — скорее всего, автор делает что-то не так или использует устаревшие практики (кроме редких продвинутых случаев).

-----

### Итог раздела 4

1.  **Given/Using** — это механизм автоматической передачи параметров (контекста) компилятором.
2.  **Extension Methods** позволяют добавлять методы (`.toJson`, `.toDatabase`) в чужие классы.
3.  **Type Classes** — это способ реализации интерфейсов "снаружи" класса. Это гибче, чем наследование.
4.  **Безопасность:** Если компилятор не найдет нужный `given`, он выдаст ошибку сборки, а не Runtime Exception (как в Spring).

-----