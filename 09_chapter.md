# Часть 9: Магия Типов (Library Author Level)

## 9.1. Типы высшего порядка (Higher-Kinded Types — HKT)

### Проблема

Представьте, вы хотите написать метод `transform`, который берет контейнер с данными, функцию и применяет её.

  * Если вы передали `List[Int]`, вы хотите получить `List[String]`.
  * Если вы передали `Option[Int]`, вы хотите получить `Option[String]`.

В Java вы не можете написать один метод для этого. Вам придется писать перегрузки для `List`, `Set`, `Optional`. Вы не можете сказать `C<T>`, где `C` — это переменная типа контейнера.

### Решение: `F[_]`

В Scala вы можете принять "Конструктор типа" как параметр.

  * **`Int`**: Это Тип (Kind: `*`). У него есть значения (1, 2).
  * **`List`**: Это **не** Тип. Это Конструктор типа (Kind: `* -> *`). У него нет значений. Значения есть у `List[Int]`.
  * **`Map`**: Это Конструктор с двумя дырками (Kind: `* -> * -> *`).

<!-- end list -->

```scala
// Интерфейс, описывающий "Нечто, что можно маппить" (Functor)
// F[_] означает: F - это не просто тип, это "контейнер", требующий одного аргумента.
trait Mappable[F[_]]:
  def map[A, B](fa: F[A])(f: A => B): F[B]

// Реализация для List
given Mappable[List] with
  def map[A, B](list: List[A])(f: A => B): List[B] = list.map(f)

// Реализация для Option
given Mappable[Option] with
  def map[A, B](opt: Option[A])(f: A => B): Option[B] = opt.map(f)

// УНИВЕРСАЛЬНЫЙ МЕТОД
// Работает и с List, и с Option, и с Future (если есть given)
def transform[F[_] : Mappable, A, B](container: F[A], func: A => B): F[B] =
  // summon достает given Mappable из контекста
  summon[Mappable[F]].map(container)(func)

// Тест
val l = transform(List(1, 2, 3), x => s"Num $x") // List("Num 1", ...)
val o = transform(Option(1), x => s"Num $x")    // Some("Num 1")
```

**Зачем это вам?**
Когда вы начнете использовать библиотеки функционального программирования (например, **Cats Effect** или **ZIO**), вы увидите сигнатуры типа:
`def logic[F[_]: Monad](request: Request): F[Response]`

Это значит: "Моя бизнес-логика не привязана к конкретному движку. Запусти меня хоть на `IO` (асинхронно), хоть на `Id` (синхронно для тестов), хоть на `Future`".

-----

## 9.2. Match Types (Типы как функции) — Scala 3

В Scala 3 вы можете писать логику `if-else` или `switch` **на уровне типов**. Это позволяет вычислять возвращаемый тип метода в зависимости от входного типа на этапе компиляции.

Представьте функцию, которая достает первый элемент.

  * Если вход `String` -\> результат `Char`.
  * Если вход `Array[T]` -\> результат `T`.
  * Иначе -\> результат `Any`.

<!-- end list -->

```scala
// Определение Match Type
type Elem[X] = X match
  case String   => Char
  case Array[t] => t
  case Iterable[t] => t
  case _        => Any

// Использование в методе
// Компилятор знает, что если x - String, то возврат - Char
def firstElement[X](x: X): Elem[X] = x match
  case s: String      => s.charAt(0)      // Elem[String] = Char
  case a: Array[_]    => a(0)             // Elem[Array[T]] = T
  case i: Iterable[_] => i.head           // Elem[Iterable[T]] = T
  case _              => x                // Fallback

val c: Char = firstElement("Hello") // Тип вывелся как Char!
val i: Int  = firstElement(Array(1, 2, 3)) // Тип вывелся как Int!
```

-----

## 9.3. Dependent Object Types (Зависимые типы)

Это концепция, где **тип зависит от значения переменной**.
В Java `Inner` класс привязан к `Outer` классу, но не к его инстансу. В Scala `v1.Inner` и `v2.Inner` — это **разные** типы.

Это используется для создания строгих доказательств в коде.

```scala
trait Dep:
  type V
  val value: V

def magic(d: Dep): d.V = d.value // Возвращаемый тип зависит от аргумента d!

// Реализация 1
val intDep = new Dep:
  type V = Int
  val value = 10

// Реализация 2
val strDep = new Dep:
  type V = String
  val value = "Scala"

val i: Int = magic(intDep)    // Компилятор знает, что тут Int
val s: String = magic(strDep) // Компилятор знает, что тут String
```

-----