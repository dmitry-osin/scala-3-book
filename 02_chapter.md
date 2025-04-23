# Часть 2: Объектно-Ориентированное Программирование

## 2.1. Классы и Объекты

В Java класс часто превращается в "свалку": поля, конструкторы, геттеры/сеттеры, статические методы, методы экземпляра — всё в одной куче.
Scala разделяет эти понятия:

1.  **`class`** — описание того, из чего состоит объект и как он себя ведет (blueprint).
2.  **`object`** — то, что существует в единственном экземпляре (синглтон/статика).

### 1\. Классы и Первичный конструктор

В Scala **конструктор — это и есть тело класса**. Вам не нужно создавать отдельный метод с именем класса. Параметры конструктора указываются сразу после имени класса.

**Java (Mental Model):**

```java
public class User {
    private final String name;
    private int age;

    public User(String name, int age) {
        this.name = name;
        this.age = age;
        System.out.println("User created");
    }
    // + Getters/Setters...
}
```

**Scala 3:**

```scala
// 1. Параметры класса — это аргументы конструктора.
// val — создает неизменяемое поле + геттер (public по дефолту).
// var — создает поле + геттер + сеттер.
// Без val/var — это просто аргумент конструктора (не становится полем класса, если не используется в методах).
class User(val name: String, var age: Int) {
  
  // 2. Тело класса — это и есть тело конструктора.
  // Этот код выполняется при создании экземпляра (new User).
  println(s"User $name created with age $age")

  // 3. Методы
  def greet(): String = s"Hi, I'm $name"
  
  // 4. Перегрузка конструкторов (Auxiliary Constructors)
  // В Scala это нужно реже из-за параметров по умолчанию (см. ниже),
  // но если нужно, используют 'def this'.
  def this(name: String) = this(name, 18) // Делегирование в основной
}

// Использование:
val u = User("Alice", 25) // В Scala 3 слово 'new' часто можно опускать (см. apply ниже)
println(u.name)           // Доступ к геттеру
u.age = 26                // Доступ к сеттеру (т.к. var)
// u.name = "Bob"         // Ошибка компиляции (т.к. val)
```

**Параметры по умолчанию (Default Arguments):**
Убийца паттерна "Telescoping Constructor" (когда у вас 10 конструкторов с разным кол-вом параметров).

```scala
class Config(host: String = "localhost", port: Int = 8080)

val c1 = Config()             // localhost, 8080
val c2 = Config("127.0.0.1")  // 127.0.0.1, 8080
val c3 = Config(port = 9000)  // localhost, 9000 (Named arguments!)
```

-----

### 2\. Objects (Синглтоны)

В Scala нет ключевого слова `static`. Вообще. Вместо этого есть `object`.
`object` объявляет класс и сразу создает его единственный экземпляр.

```scala
object DatabaseConnection {
  private val url = "jdbc:..."
  
  def connect(): Unit = println(s"Connecting to $url")
}

// Использование (как статика в Java):
DatabaseConnection.connect()
```

*Это потокобезопасно и лениво (инициализируется при первом обращении).*

-----

### 3\. Companion Objects (Компаньоны)

Это замена статической части обычного класса.
Если у вас есть `class X` и `object X` **в одном файле**, они называются **компаньонами**.

  * **Суперспособность:** Они имеют доступ к `private` полям друг друга.

<!-- end list -->

```scala
class Circle(private val radius: Double) {
  import Circle._ // Импорт статики из компаньона
  
  def area: Double = calculateArea(radius)
}

object Circle {
  private val Pi = 3.14159
  
  // Приватный метод компаньона, но класс Circle его видит
  private def calculateArea(r: Double): Double = Pi * r * r
}
```
-----

### 4\. Метод `apply`: Магия отсутствия `new`

Вы заметите, что в Scala редко пишут `new List(...)` или `new User(...)`. Обычно пишут просто `List(...)`.
Это работает благодаря специальному методу `apply` в объекте-компаньоне.

**Правило:** Вызов объекта как функции `Object()` компилятор превращает в `Object.apply()`.

```scala
class Person(val name: String)

object Person {
  // Фабричный метод
  def apply(name: String): Person = new Person(name)
}

// Использование:
val p1 = Person.apply("Bob") // Явный вызов
val p2 = Person("Bob")       // Синтаксический сахар (выглядит как конструктор)
```

> **Scala 3 Update:** В Scala 3 компилятор научился генерировать этот метод автоматически для обычных классов, если вы их вызываете без `new`. Но понимать механизм `apply` критически важно, так как он используется в коллекциях (`List(1,2)`), функциях и многих библиотеках.

-----

### Итог раздела 2.1

1.  **Первичный конструктор** объявляется прямо в заголовке класса: `class User(val id: Int)`.
2.  **`val`/`var` в конструкторе** автоматически создают поля и геттеры/сеттеры.
3.  **`static` не существует**. Всё, что должно быть статическим, выносится в `object` (компаньон).
4.  **`apply`** позволяет создавать объекты без слова `new`, имитируя вызов функции.

-----

## 2.2. Case Classes & Enums (Моделирование данных)

### 1\. Case Classes (Умные DTO)

Обычные классы в Scala (`class`) предназначены для инкапсуляции состояния и поведения (сервисы, контроллеры, connection pools).
**Case Classes** предназначены для хранения **неизменяемых данных** (DTO, Events, Messages, Configs).

Когда вы добавляете слово `case` перед `class`, компилятор делает за вас огромную работу.

```scala
// Однострочное определение
case class User(id: Long, name: String, email: String)
```

**Что вы получаете бесплатно (The Magic):**

1.  **Immutability:** Все параметры конструктора автоматически становятся `public val`.
2.  **No `new`:** Автоматически генерируется метод `apply`, поэтому `new User(...)` писать не нужно.
3.  **Value Equality:** Генерируются `equals` и `hashCode` **по полям**, а не по ссылке. Два разных объекта с одинаковыми данными равны.
4.  **Readable String:** Генерируется красивый `toString` (`User(1, "Bob", ...)`).
5.  **Pattern Matching:** Генерируется метод `unapply`, позволяющий разбирать объект в `match` (об этом в разделе 3.3).
6.  **Copying:** Генерируется метод `copy`.

#### Метод `copy` (Замена Сеттеров)

Так как все поля `val`, вы не можете сделать `user.name = "Alice"`. Как же изменить поле?
Вы создаете **копию** объекта с измененным полем. Это база функционального подхода: старый объект остается неизменным (безопасно для многопоточности), новый содержит изменения.

```scala
val user1 = User(1, "Bob", "bob@gmail.com")

// Хотим сменить email.
// Метод copy принимает именованные аргументы для тех полей, которые нужно изменить.
val user2 = user1.copy(email = "bob_new@gmail.com")

println(user1) // User(1, Bob, bob@gmail.com) — старый жив и здоров
println(user2) // User(1, Bob, bob_new@gmail.com) — новый создан
```

-----

### 2\. Enums и ADT (Алгебраические Типы Данных)

В Java `enum` — это просто список констант. В Scala 3 `enum` — это полноценный инструмент для создания **ADT (Algebraic Data Types)**.

ADT описывают данные через "И" (Product types, как case class: имя И возраст) и "ИЛИ" (Sum types: Успех ИЛИ Ошибка).

#### А. Простой Enum (как в Java)

```scala
enum Color:
  case Red, Green, Blue

// Использование
val c = Color.Red
```

#### Б. Параметризованный Enum (как в Java)

Enum может иметь конструктор и методы.

```scala
enum Planet(mass: Double, radius: Double):
  private final val G = 6.67300E-11
  
  def surfaceGravity: Double = G * mass / (radius * radius)
  
  case Earth extends Planet(5.976e+24, 6.37814e6)
  case Mars  extends Planet(6.421e+23, 3.3972e6)
```

#### В. ADT (Sum Types) — The Game Changer

Вот здесь Scala уходит далеко вперед. Элементы enum-а могут быть **разными по структуре**. Это позволяет моделировать события или состояния, которые не укладываются в плоскую таблицу.

В Java для этого приходится использовать `sealed interface` + кучу `record` или классов (начиная с Java 17). В Scala это лаконично.

*Пример: Модель команд для UI*

```scala
enum Command:
  // Просто синглтон (без данных)
  case Quit 
  
  // Содержит данные (Product type)
  case Move(x: Int, y: Int) 
  
  // Содержит сложные данные
  case Write(text: String, mode: String)

// Как с этим работать? Только через Pattern Matching!
def execute(cmd: Command): Unit = cmd match
  case Command.Quit => 
    println("Bye!")
  case Command.Move(x, y) => 
    println(s"Moving to $x, $y")
  case Command.Write(text, _) => 
    println(s"Writing: $text")
```

Это обеспечивает **Compile-time safety**: если вы добавите новую команду в Enum, компилятор в месте `match` скажет: "Эй, ты забыл обработать новый кейс\!". В Java `switch` это тоже пытается делать, но в Scala это основа языка.

-----

### 3\. Sealed Traits (Классический подход)

До Scala 3 (и иногда сейчас для сложной иерархии) вместо `enum` использовали комбинацию `sealed trait` и `case class`. Вы часто встретите это в существующем коде.

  * **`sealed`**: Означает, что все наследники этого трейта должны находиться **в этом же файле**. Это позволяет компилятору знать *все* возможные варианты (exhaustiveness check).

<!-- end list -->

```scala
// То же самое, что enum Command выше, но в синтаксисе Scala 2 / Classic
sealed trait Command
object Command {
  case object Quit extends Command
  case class Move(x: Int, y: Int) extends Command
  case class Write(text: String) extends Command
}
```

*В Scala 3 лучше использовать `enum`, так как это более краткий сахар над той же самой концепцией.*

-----

### Итог раздела 2.2

| Концепция        | Java                                                 | Scala 3                         |
| :--------------- | :--------------------------------------------------- | :------------------------------ |
| Неизменяемый DTO | `record User(String name) {}`                        | `case class User(name: String)` |
| Изменение полей  | Сеттеры (Mutation) или Wither-методы (boilerplate)   | Метод `copy` (из коробки)       |
| Enum с данными   | Сложная иерархия классов или `sealed` интерфейсы     | `enum` с параметрами (ADT)      |
| Сравнение        | `equals()` нужно переопределять (до Java 16 Records) | По значению (из коробки)        |

-----

## 2.3. Трейты (Traits)

В Java у вас есть четкое разделение:

  * **Interface**: Контракт, дефолтные методы (с Java 8), никакой памяти (стейта), только статические константы.
  * **Abstract Class**: Контракт, методы, полноценный стейт, конструкторы, но наследоваться можно только от одного.

В Scala **Trait (Трейт)** объединяет лучшее из обоих миров. Это интерфейсы, которые могут содержать поля, методы и поведение, и их можно "подмешивать" (mix-in) во множество классов.

### 1\. Трейты как Интерфейсы

Базовое использование идентично Java-интерфейсам.

```scala
trait Logger {
  // Абстрактный метод
  def log(msg: String): Unit 
  
  // Реализованный метод (как default в Java)
  def info(msg: String): Unit = log(s"[INFO] $msg")
}

class ConsoleLogger extends Logger {
  // override обязателен при переопределении конкретных методов,
  // но опционален при реализации абстрактных (в Scala 3).
  // Для чистоты кода лучше писать override всегда.
  override def log(msg: String): Unit = println(msg)
}
```

### 2\. Трейты со Состоянием (State)

В Java интерфейсах вы не можете объявить `private int counter;`. В трейтах Scala — можете.

```scala
trait IdGenerator {
  private var counter = 0 // Поле состояния внутри трейта!
  
  def nextId(): Int = {
    counter += 1
    counter
  }
}

class UserParams extends IdGenerator {
  val id = nextId() // Работает
}
```

*Под капотом Scala компилятор хитро вплетает эти поля в байт-код целевого класса.*

-----

### 3\. Множественное наследование и Mixins

В Java класс делает `implements A, B`. В Scala класс "расширяет" (extends) один трейт/класс и "подмешивает" (with) остальные.

В Scala 3 синтаксис стал проще, можно использовать запятые, но ключевое слово `with` всё ещё используется для создания типов на лету.

```scala
trait A
trait B
class Base

// Класс C наследует Base и подмешивает A и B
class C extends Base, A, B 
// В Scala 2 это выглядело бы как: extends Base with A with B
```

### 4\. Проблема Ромба и Линеаризация (Linearization)

Самый сложный вопрос на собеседованиях по C++ или Java (с дефолтными методами): **Что будет, если класс наследует два трейта, у которых есть метод с одинаковой сигнатурой?**

Java заставит вас переопределить метод и явно выбрать `InterfaceA.super.method()`.
Scala решает это автоматически через механизм **Линеаризации классов**.

**Правило "Stackable Modifications":**
При вызове `super` Scala вызывает метод не "родителя" в иерархии наследования, а "следующего справа налево" трейта в списке смешивания.

```scala
trait Writer {
  def write(msg: String): Unit = println(msg)
}

trait UpperCase extends Writer {
  // super.write вызовет метод следующего трейта в цепочке
  override def write(msg: String): Unit = super.write(msg.toUpperCase)
}

trait Trim extends Writer {
  override def write(msg: String): Unit = super.write(msg.trim)
}

// ВНИМАНИЕ НА ПОРЯДОК:
// Сначала выполняется Trim (последний подмешанный), потом UpperCase, потом Writer.
class MyWriter extends Writer, UpperCase, Trim

val w = MyWriter()
w.write("  hello  ")
// Логика:
// 1. Вызов MyWriter.write (наследован от Trim)
// 2. Trim делает trim ("hello") -> вызывает super.write
// 3. super для Trim в этой цепочке — это UpperCase! (а не Writer)
// 4. UpperCase делает toUpperCase ("HELLO") -> вызывает super.write
// 5. Writer печатает "HELLO"
```

Это позволяет строить **цепочки обязанностей** (Decorator Pattern) просто через наследование, без создания классов-оберток.

-----

### 5\. Параметры трейтов (Trait Parameters) — Scala 3 Feature

В Scala 2 трейты не могли иметь параметров конструктора. Это была главная причина использовать абстрактные классы.
В Scala 3 это ограничение снято.

```scala
// Теперь трейт выглядит как абстрактный класс
trait Greeter(val greeting: String) {
  def greet(name: String): Unit = println(s"$greeting, $name")
}

class EnglishGreeter extends Greeter("Hello")
class RussianGreeter extends Greeter("Привет")
```

**Важное отличие от Абстрактного Класса:**
Если вы наследуете несколько трейтов с параметрами, правила передачи аргументов становятся сложнее, но архитектурно трейты гибче, так как их можно смешивать, а абстрактный класс — только один.

-----

### Итог раздела 2.3

1.  **Трейты** = Интерфейсы + Реализация + Состояние.
2.  **Множественное наследование** работает через Mixins.
3.  **Линеаризация** определяет порядок вызова `super` (справа налево). Это позволяет наслаивать поведение (как декораторы).
4.  **Trait Parameters** в Scala 3 позволяют передавать аргументы в трейты, почти убивая необходимость в абстрактных классах.

-----

## 2.4. Модификаторы доступа и наследования

В Java система доступа довольно запутанная: `public` (везде), `private` (класс), `protected` (наследники + пакет) и package-private (дефолт, только пакет).

Scala упрощает правила доступа, но усложняет (в хорошем смысле) правила наследования.

### 1\. Модификаторы доступа (Visibility)

В Scala **по умолчанию всё `public`**. Вам не нужно писать `public class` или `public void`.

| Модификатор    | Scala                           | Java Comparison                                  |
| :------------- | :------------------------------ | :----------------------------------------------- |
| (нет)          | **Public** (видно везде)        | `public`                                         |
| `private`      | Только этот класс (и компаньон) | `private`                                        |
| `protected`    | **Только наследники**           | `protected` (но **без** доступа внутри пакета\!) |
| `private[pkg]` | Видно внутри пакета `pkg`       | package-private (default in Java)                |

#### Scoped Private (`private[x]`)

Это киллер-фича для модульности. Вы можете открыть доступ к методу не всему миру, а только конкретному пакету (и его подпакетам). Это позволяет создавать "публичные API модуля", скрывая кишки реализации, даже если они разбросаны по разным файлам внутри пакета.

```scala
package com.company.core

class Engine {
  // Видно только внутри класса Engine
  private val secret = 42
  
  // Видно любому классу в пакете com.company.core (и sub-packages)
  // Например, класс com.company.core.utils.Helper увидит это поле.
  // Но класс com.company.ui.Window — нет.
  private[core] val sharedState = "Internal logic"
  
  // Видно только наследникам (не видно соседям по пакету!)
  protected val legacyConfig = true
}
```

-----

### 2\. Модификаторы наследования (Scala 3)

В Java мы часто забываем писать `final`, и классы остаются открытыми для наследования по умолчанию. Это приводит к "Fragile Base Class Problem": кто-то наследуется от вашего класса, переопределяет метод, ломает инварианты, а вы потом боитесь обновить библиотеку.

Scala 3 меняет правила игры, вводя строгую политику расширения.

#### A. `final` (Как в Java)

Класс нельзя наследовать. Точка.

  * **Best Practice:** Делайте классы `final` по умолчанию, если не планируете иного.

#### B. `sealed` (Изолированный)

Класс можно наследовать, но **только в том же файле**.

  * Это гарантия для компилятора, что он знает *всех* наследников.
  * Используется для Enums, ADT и жестких иерархий.

#### C. `open` (Новинка Scala 3)

Класс **явно** разрешен для наследования кем угодно (в любом файле).

  * Это сигнал разработчику: "Автор этого класса подумал о наследовании, предусмотрел хуки и гарантирует, что `override` ничего не сломает".
  * Если вы попробуете наследоваться от обычного класса (не `open` и не `final`) в другом файле, компилятор выдаст предупреждение (при включенной опции `-source:future`), требуя явного согласия.

<!-- end list -->

```scala
// 1. Запрещено наследовать
final class DatabaseConnection

// 2. Можно наследовать только здесь (для pattern matching)
sealed trait Event
case class Login(user: String) extends Event
case class Logout(user: String) extends Event

// 3. Спроектирован для расширения (например, базовый контроллер фреймворка)
open class BaseController {
  def handleRequest(): Unit = ???
}

// 4. Обычный класс
class UserUtils
// Если кто-то в другом файле напишет "class MyUtils extends UserUtils",
// компилятор может ругаться: "Ad-hoc extension of non-open class".
```

-----

### Итог раздела 2.4

1.  **Public по умолчанию:** Меньше шума.
2.  **`protected` строже:** Только наследники, пакет не видит.
3.  **`private[package]`:** Точный контроль видимости внутри модулей (лучше, чем Java package-private).
4.  **Наследование:**
      * `final`: Запрещено.
      * `sealed`: Ограничено файлом (для ADT).
      * `open`: Разрешено везде (explicit design).

-----