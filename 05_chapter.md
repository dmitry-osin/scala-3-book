# Часть 5: Продвинутая система типов (Application Level)

## 5.1. Дженерики и Вариантность

Синтаксис дженериков прост: квадратные скобки `[T]` вместо угловых `<T>`.
Но магия кроется в значках `+` и `-` перед именем типа.

### 1\. Инвариантность (`[T]`) — Как в Java

Если вы пишете `class Box[T]`, то `Box[String]` и `Box[Any]` — это **совершенно разные, несовместимые типы**. Вы не можете присвоить один другому.

Это поведение по умолчанию для **мутабельных** структур (как `Array` или `var` внутри класса), чтобы предотвратить ошибки.

```scala
class Box[T](var value: T)

val stringBox = new Box[String]("Hello")
// val anyBox: Box[Any] = stringBox 
// ОШИБКА КОМПИЛЯЦИИ! 
// Если бы это разрешили, мы могли бы сделать: anyBox.value = 123
// И тогда stringBox (который думает, что там String) сломался бы при чтении.
```

### 2\. Ковариантность (`[+T]`) — Producer

Мы говорим: "Если `String` является подтипом `Any`, то и `List[String]` является подтипом `List[Any]`".

Это безопасно только если мы **только читаем** данные (Producer) и никогда их не меняем.
Именно поэтому `List`, `Vector`, `Option` в Scala ковариантны.

  * **Синтаксис:** `+` означает "следует за иерархией типа".
  * **Java аналог:** `? extends T` (Use-site variance), но в Scala это задается один раз при объявлении класса (Declaration-site variance).

<!-- end list -->

```scala
// Immutable контейнер (только чтение)
class Container[+T](val element: T)

val strings: Container[String] = new Container("Test")
val objects: Container[Any] = strings // РАБОТАЕТ!

// Это позволяет писать универсальные методы:
def printAnything(c: Container[Any]) = println(c.element)

printAnything(strings) // Работает, так как Container[String] <: Container[Any]
```

### 3\. Контравариантность (`[-T]`) — Consumer

Это взрывает мозг новичкам, но это логично.
Если у вас есть `Printer[Any]` (умеет печатать всё), можете ли вы использовать его там, где нужен `Printer[String]`?
**Да\!** Если он печатает *всё*, то строку он точно напечатает.

Отношение инвертируется: `Printer[Any]` является **подтипом** `Printer[String]`.

  * **Синтаксис:** `-` означает "идет против иерархии типа".
  * **Где используется:** Обработчики событий, сериализаторы, функции. `Function1[-A, +B]` — функция контравариантна по аргументу и ковариантна по результату.

<!-- end list -->

```scala
trait Printer[-T]:
  def print(item: T): Unit

val anyPrinter: Printer[Any] = item => println(item)
val stringPrinter: Printer[String] = anyPrinter // РАБОТАЕТ!

// Почему это важно?
// Если библиотека просит "дай мне принтер для строк", 
// я могу дать ей свой мощный принтер для всего.
```

-----

## 5.2. Алгебра типов (Scala 3)

В Scala 3 типы можно складывать и умножать. Это делает моделирование данных невероятно точным.

### 1\. Union Types (Объединение `|`) — "ИЛИ"

Переменная может содержать значение типа A **или** типа B.
Это не то же самое, что `Either`. `Either` — это *класс-обертка* (`Left/Right`). `Union Type` — это *тип самой ссылки*, без оберток (Erasure type).

**Кейс:** Работа с API, которое возвращает "Строку или Число".

```scala
// Тип id может быть String ИЛИ Int
def lookup(id: String | Int): Unit = 
  // Компилятор заставляет обработать оба варианта
  id match
    case s: String => println(s"Searching by name: $s")
    case i: Int    => println(s"Searching by ID: $i")

lookup("Bob") // OK
lookup(123)   // OK
// lookup(true) // Ошибка компиляции
```

Также это замена `Checked Exceptions` в сигнатуре:

```scala
// Метод возвращает User или Error (без Either)
def getUser(id: Int): User | String =
  if id > 0 then User(id) else "Not Found"
```

### 2\. Intersection Types (Пересечение `&`) — "И"

Тип, который объединяет контракты нескольких типов одновременно.

```scala
trait Resetable:
  def reset(): Unit

trait Closeable:
  def close(): Unit

// service должен реализовывать И Resetable, И Closeable
def shutdown(service: Resetable & Closeable): Unit =
  service.reset()
  service.close()
```

-----

## 5.3. Opaque Type Aliases (Zero-cost Wrappers)

**Проблема:** В Java/Scala мы часто используем примитивы для идентификаторов (`userId: String`, `orderId: String`). Легко перепутать аргументы местами.
Создавать класс-обертку `case class UserId(id: String)` — это накладно по памяти (создается объект в куче).

**Решение Scala 3:** `opaque type`.
Это **новый тип** для компилятора, но **обычный примитив** в Runtime (в байт-коде). Абсолютный zero-overhead.

```scala
object Domain:
  // 1. Объявляем типы
  opaque type UserID = Int
  opaque type OrderID = Int

  // 2. Методы для создания (валидации) и извлечения
  // Внутри этого объекта UserID и Int — это одно и то же.
  object UserID:
    def apply(id: Int): UserID = id // Можно добавить проверки (id > 0)
    
    // Extension method, чтобы достать значение обратно
    extension (u: UserID) def toInt: Int = u 

import Domain._

val uid: UserID = UserID(100)
val oid: OrderID = ??? // OrderID(100) - представим, что есть такой метод

// val x: Int = uid      // ОШИБКА: UserID != Int (снаружи модуля)
// val test: UserID = oid // ОШИБКА: UserID != OrderID (хотя внутри оба Int)

// В рантайме это просто: int u = 100;
```

Это идеальный способ делать **Value Objects** (DDD) с производительностью примитивов.

-----

### Итог раздела 5

1.  **Covariance (`+T`):** `List[String]` -\> `List[Any]`. Для неизменяемых данных (Output).
2.  **Contravariance (`-T`):** `Printer[Any]` -\> `Printer[String]`. Для потребителей данных (Input).
3.  **Union Types (`A | B`):** Гибкость типов без оберток `Either`.
4.  **Opaque Types:** Безопасность типов без нагрузки на GC.

-----