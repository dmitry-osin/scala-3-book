# Часть 3: Функциональное Программирование (FP Core)

## 3.1. Функции как объекты первого класса

Фраза "First-class citizen" означает, что функции можно делать всем тем же, что и обычными переменными:

1.  Присваивать переменным.
2.  Передавать как аргументы в другие функции.
3.  Возвращать из функций.

В Java есть функциональные интерфейсы (`Function<T, R>`, `Predicate<T>`, `Consumer<T>`).
В Scala есть **функциональные типы**.

### 1\. Типы функций (Function Types)

Синтаксис типов в Scala предельно чист. Стрелка `=>` — это всё, что вам нужно.

  * **Java:** `Function<String, Integer>`

  * **Scala:** `String => Int`

  * **Java:** `BiFunction<Integer, Integer, String>`

  * **Scala:** `(Int, Int) => String`

  * **Java:** `Consumer<String>` (принимает, ничего не возвращает)

  * **Scala:** `String => Unit`

<!-- end list -->

```scala
// Объявление переменной, которая хранит функцию
val stringLength: String => Int = str => str.length

// Вызов
val len = stringLength("Scala") // 5
```

-----

### 2\. Анонимные функции (Лямбды)

Синтаксис похож на Java, но используется `=>` вместо `->`.

```scala
// Java: (x) -> x + 1
val increment = (x: Int) => x + 1

// Если типы понятны из контекста, их можно опустить
val add = (a: Int, b: Int) => a + b
```

#### Placeholder Syntax (`_`) — Сахар

Если параметр используется в теле функции **один раз**, его можно не именовать, а заменить на `_`.

```scala
val numbers = List(1, 2, 3)

// Полная версия:
numbers.map(x => x + 1)

// Сокращенная версия (Placeholder):
// Первый _ заменяет первый аргумент
numbers.map(_ + 1) 

// Для двух аргументов:
// (a, b) => a + b превращается в:
val sum: (Int, Int) => Int = _ + _ 
// Первый _ — это первый аргумент, второй _ — это второй аргумент.
```

> **Важно:** `_` работает позиционно. `_ + _` развернется в `(x, y) => x + y`, а не в `x => x + x`.

-----

### 3\. Функции высшего порядка (HOF)

Это функции, которые принимают другие функции. Вы будете писать их реже, чем использовать, но понимать сигнатуру нужно.

```scala
// Метод принимает:
// 1. Число a
// 2. Число b
// 3. Функцию operation, которая знает, как превратить два Int в Int
def calculate(a: Int, b: Int, operation: (Int, Int) => Int): Int =
  operation(a, b)

// Использование:
calculate(10, 5, (x, y) => x + y)       // 15
calculate(10, 5, _ * _)                 // 50 (умножение через placeholder)
calculate(10, 5, (x, y) => Math.max(x,y)) // 10
```

-----

### 4\. Методы (`def`) vs Функции (`val`)

Это тонкий момент.

  * **`def` (Метод):** Это часть класса/объекта. Аналог метода в Java. Он не является объектом сам по себе (пока вы его не превратите). Он вычисляется каждый раз при вызове.
  * **`val` (Функция):** Это объект (экземпляр трейта `FunctionN`). Он создается при инициализации переменной.

**Eta-expansion (Превращение метода в функцию):**
В Java вы используете `::` (method reference), чтобы передать метод туда, где ждут лямбду. Scala делает это автоматически или через `_`.

```scala
// Это метод (часть класса)
def isEvenMethod(i: Int): Boolean = i % 2 == 0

val nums = List(1, 2, 3, 4)

// 1. Автоматическая конвертация (Eta-expansion)
// map ожидает функцию (Int => B). Мы передаем имя метода.
// Компилятор сам создает лямбду x => isEvenMethod(x)
val evens = nums.filter(isEvenMethod)

// 2. Ручная конвертация (иногда нужна для отладки или сложного кода)
val predicateFunc: Int => Boolean = isEvenMethod _
```

-----

### 5\. Каррирование (Currying) и Множественные списки параметров

В Scala метод может иметь **несколько** списков параметров `()()`.
Это позволяет передавать аргументы по частям (частичное применение).

```scala
// Обычный метод
def add(x: Int, y: Int): Int = x + y

// Каррированный метод (два списка параметров)
def addCurried(x: Int)(y: Int): Int = x + y

// Использование:
val result = addCurried(10)(5) // 15

// Зачем? Частичное применение!
// Мы фиксируем первый аргумент (10) и получаем функцию, ожидающую второй аргумент.
val addTen: Int => Int = addCurried(10)

println(addTen(5)) // 15
println(addTen(20)) // 30
```

**Практическая польза:**
Это часто используется для создания DSL и передачи контекста.
Например, `list.foldLeft(0)(_ + _)` — здесь `0` это начальное значение (первая скобка), а функция сложения — это вторая скобка.

-----

### Итог раздела 3.1

1.  **Типы функций:** `String => Int` понятнее, чем `Function<String, Integer>`.
2.  **Placeholders:** `_ + 1` делает код очень компактным.
3.  **HOF:** Функции передаются как аргументы повсеместно.
4.  **Currying:** `def foo(a: Int)(b: Int)` позволяет создавать новые функции путем фиксации части аргументов.

-----

## 3.2. Работа с коллекциями (Immutable Collections)

Пакет `scala.collection.immutable` импортируется по умолчанию. Когда вы пишете `List` или `Map`, вы получаете неизменяемую версию.

### 1\. Иерархия и основные типы

В отличие от Java, где `List` — это интерфейс, а `ArrayList` — реализация, в Scala часто используют конкретные фабрики трейтов.

#### A. `List` (Связанный список)

Это **не** ArrayList. Это классический односвязный список (LinkedList): `Head` (элемент) + `Tail` (ссылка на остаток списка).

  * **Плюсы:** Моментальное добавление в начало (`O(1)`), идеален для рекурсии и паттерн-матчинга.
  * **Минусы:** Медленный доступ по индексу (`O(n)`).
  * **Аналог Java:** Нет прямого аналога в стандартном использовании (Java `LinkedList` ужасен по памяти), это ближе к структуре Lisp.

#### B. `Vector` (Замена ArrayList)

Если вам нужен случайный доступ по индексу (random access), используйте `Vector`.

  * Это широкое дерево (trie). Доступ к элементу фактически константный (эффективно `O(1)`).
  * Иммутабельный, но операции обновления очень быстры благодаря sharing-структуре (новый вектор переиспользует большую часть старого).

#### C. `Set` и `Map`

Работают так же, как в Java, но неизменяемы.
`Map` — это набор пар (Tuple2).

```scala
// Создание коллекций (метод apply работает везде)
val list = List(1, 2, 3)
val vector = Vector(1, 2, 3)
val set = Set(1, 2, 3, 1) // Set(1, 2, 3)

// Синтаксис Map: ключ -> значение
val map = Map("Java" -> 1995, "Scala" -> 2004)
```

-----

### 2\. Операции: Богатый API

В Java (до Streams) операции были бедными. В Scala методы `map`, `filter` и т.д. встроены прямо в коллекции.

> **Важное отличие от Java Streams:**
> В Java `list.stream().map(...).collect(...)` — это **ленивая** цепочка. Ничего не происходит до терминальной операции.
> В Scala `list.map(...)` — это **жадная (eager)** операция. Она сразу создает новый `List`.

```scala
val nums = List(1, 2, 3, 4, 5, 6)

// 1. map (Трансформация)
val doubled = nums.map(_ * 2) // List(2, 4, 6...)

// 2. filter (Выборка)
val evens = nums.filter(_ % 2 == 0) // List(2, 4, 6)

// 3. Цепочки (Chain)
// В отличие от Java, здесь на каждом шаге создается промежуточная коллекция.
// Для огромных данных это может быть накладно по памяти (см. LazyList ниже).
val result = nums
  .filter(_ > 2)
  .map(x => s"Number: $x")
  .mkString(", ") // Аналог Collectors.joining

// 4. find (Возвращает Option)
val firstEven: Option[Int] = nums.find(_ % 2 == 0) // Some(2)
```

-----

### 3\. flatMap (Уплощение)

Король монад. Если ваша функция возвращает коллекцию, `map` даст вам `List[List[String]]`. `flatMap` даст плоский `List[String]`.

```scala
val phrases = List("Hello World", "Scala is great")

// map: List(Array(Hello, World), Array(Scala, is, great))
val wordsBad = phrases.map(_.split(" ")) 

// flatMap: List(Hello, World, Scala, is, great)
val wordsGood = phrases.flatMap(_.split(" "))
```

-----

### 4\. Свертка: foldLeft

Аналог `reduce` в Java, но мощнее, так как позволяет менять возвращаемый тип (например, свернуть список чисел в строку или в Map).
В Scala есть `foldLeft` и `foldRight`. **Всегда используйте `foldLeft`** (он оптимизирован под хвостовую рекурсию и не переполнит стек).

```scala
val prices = List(10, 20, 30)

// Аргументы: (Начальное значение) (Функция аккумуляции)
// acc — накопленный результат, curr — текущий элемент
val total = prices.foldLeft(0) { (acc, curr) => 
  acc + curr 
}
// Короткая запись: prices.foldLeft(0)(_ + _)
```

-----

### 5\. Конструктор списка (`::`) и операторы

Вы часто увидите такие "иероглифы". В Scala любой метод, заканчивающийся на `:`, право-ассоциативен (вызывается на объекте справа).

  * `::` (произносится "cons") — добавить элемент в **голову** списка.
  * `Nil` — пустой список.

<!-- end list -->

```scala
// Эти две записи эквивалентны:
val list1 = List(1, 2, 3)
val list2 = 1 :: 2 :: 3 :: Nil 

// Как это читается компилятором:
// Nil.::(3).::(2).::(1) -> создается список с конца.
```

**Добавление элементов (создание новых коллекций):**

  * `elem +: list` — добавить в начало (Prepend).
  * `list :+ elem` — добавить в конец (Append). *Внимание: для List это O(N), используйте Vector\!*
  * `list1 ++ list2` — объединение двух коллекций.

-----

### 6\. LazyList (Аналог Java Stream)

Если вам нужна ленивость (как в Java Streams) или работа с бесконечными последовательностями, используйте `LazyList` (в старых версиях Scala он назывался `Stream`).

Элементы вычисляются только тогда, когда вы к ним обращаетесь.

```scala
// Бесконечный поток, начиная с 1
val naturals: LazyList[Int] = LazyList.from(1)

// Вычисления не происходят, пока мы не попросим результат
val first10Evens = naturals
  .filter(_ % 2 == 0)
  .map(_ * 2)
  .take(10) // Взять первые 10
  .toList   // Принудительное вычисление (Terminal operation)
```

-----

### 7\. Java Converters (Интероп)

Вы будете постоянно гонять коллекции туда-сюда между библиотеками Java и кодом Scala.
Для этого есть `scala.jdk.CollectionConverters`.

```scala
import scala.jdk.CollectionConverters._

// Java -> Scala
val javaList = new java.util.ArrayList[String]()
javaList.add("Java")

val scalaList = javaList.asScala.toList // Превратили в иммутабельный Scala List

// Scala -> Java
val myScalaMap = Map("key" -> "value")
val myJavaMap = myScalaMap.asJava // Получили java.util.Map
```

-----

### Итог раздела 3.2

1.  **Immutability:** Списки не меняются. Хотите изменить — создавайте новый (это дешево благодаря разделению структуры данных в памяти).
2.  **List** — для головы/хвоста, **Vector** — для индексов.
3.  **Eager Operations:** Методы `map`/`filter` выполняются сразу.
4.  **LazyList:** Для ленивых вычислений (аналог Stream API).
5.  **Interoperability:** `.asJava` / `.asScala` спасают жизнь.

-----

## 3.3. Pattern Matching (Сопоставление с образцом)

Механизм PM состоит из двух фаз:

1.  **Check:** Подходит ли объект под шаблон? (Тип, константа, структура).
2.  **Bind:** Если подходит, извлечь данные из объекта в переменные.

### 1\. Основы и Типизированные паттерны

`match` — это выражение. Оно возвращает результат.

```scala
val result = obj match
  // 1. Константа
  case 0 => "Zero"
  case true => "True"
  
  // 2. Типизированный паттерн (instanceof + cast)
  // Переменная 's' доступна только справа от => и уже имеет тип String
  case s: String => s"Text of length ${s.length}"
  
  // 3. Wildcard (аналог default)
  case _ => "Something else"
```

### 2\. Деконструкция Case Classes (Deep Matching)

Это самая частая операция. Мы "матчим" структуру объекта. Это обратная операция конструктору.

```scala
case class User(name: String, age: Int, role: String)

val user = User("Alice", 25, "Admin")

val message = user match
  // Паттерн: Имя любое (bind to n), возраст любой (bind to a), роль ОБЯЗАТЕЛЬНО "Admin"
  case User(n, a, "Admin") => 
    s"Welcome, Administrator $n ($a)"
    
  // Паттерн: Имя "Bob", остальное неважно
  case User("Bob", _, _) => 
    "Hi Bob!"
    
  // Паттерн: Любой другой юзер
  case User(n, _, r) => 
    s"User $n is just a $r"
```

*Обратите внимание: мы не вызывали `user.getName()`. Мы разобрали объект прямо в сигнатуре `case`.*

### 3\. Guards (Условия в паттернах)

Иногда одной структуры мало, нужно проверить условие. Используйте `if` прямо в кейсе.

```scala
val user = User("Alice", 17, "User")

user match
  // Сматчить структуру User, извлечь age, НО войти сюда только если age < 18
  case User(name, age, _) if age < 18 => 
    s"Access denied for $name. Come back in ${18 - age} years."
    
  case _ => "Access granted"
```

### 4\. Паттерны в списках (Recursion Friendly)

Здесь раскрывается мощь связных списков. Мы можем матчить голову и хвост.

```scala
val list = List(1, 2, 3)

val description = list match
  // Пустой список
  case Nil => "Empty"
  
  // Список ровно из одного элемента
  case List(x) => s"Single element: $x"
  
  // Список ровно из двух элементов (конкретных)
  case List(1, 2) => "One and Two"
  
  // Голова (первый элемент) и Хвост (остальной список)
  // Если list = List(1, 2, 3), то head = 1, tail = List(2, 3)
  case head :: tail => s"Starts with $head, rest has size ${tail.size}"
```

Это стандартный паттерн для написания рекурсивных функций в FP:

```scala
def sum(list: List[Int]): Int = list match
  case Nil => 0               // Базовый случай
  case head :: tail => head + sum(tail) // Рекурсивный шаг
```

### 5\. Sealed Trait Exhaustiveness Check

Если вы матчитесь по `sealed trait` или `enum`, компилятор знает всех наследников. Если вы забудете обработать какой-то вариант, компилятор выдаст **Warning** (в Scala 3 часто Error).

```scala
sealed trait Status
case object Active extends Status
case object Inactive extends Status
case object Suspended extends Status // Допустим, добавили новый статус

def handle(s: Status) = s match
  case Active => "Go"
  case Inactive => "Stop"
  // Компилятор закричит: "Match is not exhaustive! It would fail on pattern case: Suspended"
```

*Это спасает от багов при расширении бизнес-логики.*

### 6\. Unapply (Магия под капотом)

Как Scala понимает, как разобрать объект `User(n, a)`?
Для этого используется метод `unapply` в объекте-компаньоне.

  * **`apply` (Конструктор):** `(String, Int) -> User`
  * **`unapply` (Деструктор):** `User -> Option[(String, Int)]`

Если `unapply` возвращает `Some(tuple)`, паттерн совпал и переменные заполняются из кортежа. Вы можете писать свои экстракторы для чего угодно (например, парсинг строки email на user и domain).

```scala
object Email:
  def unapply(str: String): Option[(String, String)] = 
    val parts = str.split("@")
    if parts.length == 2 then Some(parts(0), parts(1)) else None

// Использование
"user@example.com" match
  case Email(user, domain) => println(s"Domain is $domain")
  case _ => println("Not an email")
```

### 7\. Pattern Matching не только в `match`

Это то, что Java-разработчики часто упускают. Деструктуризация работает везде\!

**А. При присваивании переменной:**

```scala
val pair = (10, "Scala")
// Распаковка кортежа сразу в переменные
val (number, text) = pair 
```

**Б. В цикле `for`:**

```scala
val map = Map("a" -> 1, "b" -> 2)

// Итерация сразу по ключу и значению
for (key, value) <- map do
  println(s"$key = $value")
```

**В. В блоке `catch`:**
Обработка исключений в Scala — это тоже Pattern Matching.

```scala
try
  dangerousMethod()
catch
  case e: IOException => println("IO Error")
  case e: NumberFormatException => println("Bad number")
```

-----

### Итог раздела 3.3

1.  **`match`** мощнее `switch`: он разбирает объекты, проверяет типы и условия.
2.  **Destructuring:** Вы можете доставать данные из глубин объекта (`case User(Address(City(name), _))`) одной строкой.
3.  **Exhaustiveness Check:** Компилятор следит, чтобы вы обработали все варианты `sealed` типов.
4.  **Everywhere:** Деструктуризация работает в `val`, `for` и `catch`.

-----

## 3.4. Обработка ошибок без исключений

Scala предлагает три основных типа-контейнера (Монады) для разных сценариев.

### 1\. `Option[T]` — Замена Null

Используется, когда значение может отсутствовать, и нам **не важно почему**. Это просто "есть" или "нет".

  * **`Some(value)`**: Значение есть.
  * **`None`**: Значения нет.

В Java есть `Optional`, но в Scala `Option` глубоко интегрирован в язык и коллекции.

```scala
val users = Map(1 -> "Alice", 2 -> "Bob")

// Метод get у Map возвращает Option[String]
val user1: Option[String] = users.get(1) // Some("Alice")
val user3: Option[String] = users.get(3) // None

// ПЛОХО (Java Style):
if (user1.isDefined) println(user1.get)

// ХОРОШО (Scala Style - map/getOrElse):
// Мы работаем с контейнером, не доставая значение явно.
val greeting = user1
  .map(name => s"Hello, $name") // Выполнится только если там Some
  .filter(_.length > 5)         // Доп. условие
  .getOrElse("Unknown User")    // Если в итоге None — вернуть дефолт

println(greeting)
```

### 2\. `Try[T]` — Изоляция исключений

Используется, когда мы вызываем **небезопасный код** (например, Java-библиотеку или ввод-вывод), который может бросить Exception.

  * **`Success(value)`**: Все прошло успешно.
  * **`Failure(exception)`**: Перехвачено исключение.

`Try` работает как `try-catch`, но упаковывает результат в объект, который можно передавать дальше.

```scala
import scala.util.{Try, Success, Failure}

def parseConfig(input: String): Try[Int] = Try {
  // Этот код выполняется "внутри защиты".
  // Если Integer.parseInt бросит NumberFormatException,
  // Try перехватит его и вернет Failure.
  Integer.parseInt(input) 
}

val result = parseConfig("123") // Success(123)
val error  = parseConfig("abc") // Failure(java.lang.NumberFormatException...)

// Обработка результата через Pattern Matching
error match
  case Success(code) => println(s"Config loaded: $code")
  case Failure(ex)   => println(s"Parsing failed: ${ex.getMessage}")

// Или через recover (аналог catch блока, который возвращает дефолт)
val safeValue = error.recover {
  case _: NumberFormatException => 0
}.get // Вернет 0
```

### 3\. `Either[L, R]` — Логические ошибки

Используется для **валидации и бизнес-логики**, когда нам **важно знать причину** ошибки, и это не обязательно Exception (например, "Недостаточно средств", "Пользователь уже существует").

  * **`Left(value)`**: Ошибка (обычно).
  * **`Right(value)`**: Успех (Правильный результат).
  * *Мнемоника:* "Right is right" (Правый — правильный).

В Scala 2.13+ `Either` является "Right-biased" (смещенным вправо). Это значит, что методы `map` и `flatMap` работают с правой стороной. Если там `Left`, они просто пропускают вычисление (short-circuit).

```scala
case class Error(code: Int, msg: String)
case class User(id: Int, name: String)

// Метод возвращает ИЛИ Ошибку, ИЛИ Юзера
def register(name: String): Either[Error, User] =
  if name.isEmpty then
    Left(Error(400, "Name is empty"))
  else if name == "admin" then
    Left(Error(403, "Admin reserved"))
  else
    Right(User(1, name))

// Цепочка вычислений (Railway Oriented Programming)
val result = register("Bob")
  .map(user => user.copy(name = user.name.toUpperCase)) // Меняем юзера, если он есть
  .map(user => s"Created user ${user.name}")            // Превращаем в сообщение

// Результат:
// Если register вернул Right(User), цепочка пройдет до конца.
// Если register вернул Left(Error), map-ы пропустятся, и result будет Left(Error).

// Финальная обработка
result match
  case Right(msg) => println(msg)
  case Left(err)  => println(s"Error ${err.code}: ${err.msg}")
```

### 4\. For-Comprehension с Монадами (Happy Path)

Это самый мощный паттерн. Представьте, что у вас есть 3 зависимых операции, каждая из которых может упасть. В Java это вложенные `if` или `try-catch` ад.
В Scala это выглядит как линейный код.

```scala
def findUser(id: Int): Option[User] = ...
def getProfile(user: User): Option[Profile] = ...
def getEmail(profile: Profile): Option[String] = ...

// Выглядит как императивный код, но это монадическая цепочка flatMap-ов
val email: Option[String] = for
  user    <- findUser(1)          // Если None -> стоп и возврат None
  profile <- getProfile(user)     // Если None -> стоп и возврат None
  email   <- getEmail(profile)    // Если None -> стоп и возврат None
yield
  email.toLowerCase

// Если хоть один шаг вернул None, результатом всего выражения будет None.
// Если все вернули Some, мы дойдем до yield.
```

-----

### Итог раздела 3.4

1.  **`Option`**: "Может быть, а может и нет". Замена `null`.
2.  **`Try`**: "Попробовать выполнить, перехватить Exception". Замена `try-catch` для интеропа.
3.  **`Either`**: "Или ошибка A, или результат B". Основа для обработки бизнес-ошибок без исключений.
4.  **Railway Oriented Programming**: Ошибки — это часть нормального потока данных, которые мы обрабатываем через `map`/`flatMap` или `for`, не прерывая стек вызовов.

-----