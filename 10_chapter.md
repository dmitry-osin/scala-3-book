# Часть 10: Многопоточность и Асинхронность

В Java мы привыкли к `Thread`, `ExecutorService` и `synchronized`.
В Scala:

  * **Никаких `synchronized`**: Мы избегаем изменяемого состояния (Shared Mutable State), поэтому блокировки не нужны.
  * **Никаких явных `Thread`**: Мы работаем с абстракциями (`Future`, `Task`, `IO`).
  * **Принцип:** "Не общайтесь, разделяя память; разделяйте память, общаясь" (Do not communicate by sharing memory; share memory by communicating).

## 10.1. Futures (Стандартная библиотека)

`scala.concurrent.Future` — это контейнер для значения, которое *появится* в будущем.

  * **Аналог Java:** `CompletableFuture` (но `Future` в Scala запускается сразу при создании, он "Eager").
  * **ExecutionContext:** Аналог `ExecutorService`. Движок, на котором выполняются потоки. Без него ничего не заработает.

### 1\. Создание и ExecutionContext

```scala
import scala.concurrent.{Future, Await, Promise}
import scala.concurrent.duration._
import scala.util.{Success, Failure}

// 1. Нам нужен пулл потоков.
// global — это ForkJoinPool по умолчанию (аналог commonPool в Java)
import scala.concurrent.ExecutionContext.Implicits.global

// 2. Запуск вычисления (сразу летит в тредпул)
val fastFuture: Future[String] = Future {
  // Тело выполняется в другом потоке
  Thread.sleep(500)
  "Result from thread"
}
```

### 2\. Callbacks vs Combinators

В Java `CompletableFuture` вы используете `thenApply`, `thenCompose`.
В Scala вы используете те же `map`, `flatMap`, что и для коллекций\!

```scala
def getUser(id: Int): Future[String] = Future {
  Thread.sleep(100)
  "User" + id
}

def getEmail(user: String): Future[String] = Future {
  Thread.sleep(100)
  user + "@mail.com"
}

// ПЛОХО (Callback Hell - как в старом JS):
getUser(1).onComplete {
  case Success(user) => 
    getEmail(user).onComplete {
      case Success(email) => println(email)
      case Failure(e) => e.printStackTrace()
    }
  case Failure(e) => e.printStackTrace()
}

// ХОРОШО (For-Comprehension):
// Это выглядит как синхронный код, но работает асинхронно!
val resultFuture: Future[String] = for
  user  <- getUser(1)          // flatMap (ждем результат)
  email <- getEmail(user)      // map (используем результат)
yield
  s"Sent to $email"

// resultFuture содержит результат цепочки или первую ошибку.
```

### 3\. Блокировка (Await)

В конце мира (например, в `main` методе или в тестах) нам иногда нужно заблокировать поток и подождать результат.
В бизнес-логике это **анти-паттерн**.

```scala
// Аналог javaFuture.get()
val result = Await.result(resultFuture, 5.seconds)
println(result)
```

-----

## 10.2. Promises (Управление Future)

Если `Future` — это доступ "только для чтения" (интерфейс для потребителя), то `Promise` — это "рычаг управления" (интерфейс для продюсера). Вы можете создать `Promise`, отдать кому-то его `future`, а потом "закомплитить" его.

Полный аналог `CompletableFuture` (где можно вызвать `.complete()`).

```scala
val p = Promise[String]()
val f: Future[String] = p.future

// В другом потоке...
new Thread(() => {
  Thread.sleep(1000)
  p.success("Manual completion") // Или p.failure(exception)
}).start()
```

-----

## 10.3. Параллельные коллекции

Если у вас есть `List` и вы хотите обработать его элементы параллельно, используя все ядра CPU.
В Java: `list.parallelStream()`.
В Scala: `.par`.

*Требует отдельной зависимости:* `"org.scala-lang.modules" %% "scala-parallel-collections" % "1.0.4"`

```scala
import scala.collection.parallel.CollectionConverters._

val list = (1 to 1000000).toList

// Обработка в несколько потоков
val result = list.par.map(_ * 2).filter(_ % 3 == 0).seq // .seq возвращает обычный List
```

-----

## 10.4. Экосистема: ZIO и Cats Effect (The Real World)

Это то, ради чего многие переходят на Scala.
Стандартные `Future` имеют проблемы:

1.  **Eager:** Они запускаются сразу. Их нельзя "описать" и запустить потом.
2.  **Memoization:** Они запоминают результат. Нельзя перезапустить (retry) тот же объект `Future`.
3.  **Thread Blocking:** Под капотом это всё еще потоки ОС (до Java 21).

Современные библиотеки используют **Fibers** (Зеленые потоки / Виртуальные потоки).
Это супер-легковесные потоки (можно создать миллион), которые управляются Runtime-ом библиотеки, а не ОС.

### Пример на ZIO (Концептуально)

ZIO — это библиотека, где всё является описанием работы (Blueprint).

```scala
// ZIO[Environment, Error, Value]
// Это НЕ запущенный поток. Это описание: "Я могу напечатать строку".
val program: ZIO[Any, Nothing, Unit] = 
  ZIO.log("Hello") *> ZIO.sleep(1.second) *> ZIO.log("World")

// Запуск (обычно делается один раз в main)
// Runtime создаст Fibers и выполнит это.
Unsafe.unsafe { implicit unsafe =>
  Runtime.default.unsafe.run(program)
}
```

**Киллер-фичи ZIO/Cats:**

  * **Cancellation:** Если пользователь закрыл браузер, вся цепочка вычислений (DB, Http) отменяется мгновенно, освобождая ресурсы. С `Future` или Java Threads это сделать сложно (нужно проверять `isInterrupted`).
  * **Resource Management:** Аналог `try-with-resources`, но асинхронный и композируемый (`ZIO.acquireRelease`).
  * **Concurrency:** `race`, `zipPar` (параллельное выполнение).

<!-- end list -->

```scala
// Взять данные из двух источников параллельно и объединить
// Если один упадет — второй отменится автоматически.
val combined = userZIO.zipPar(ordersZIO)
```

-----

## 10.5. Модель Акторов (Akka / Pekko)

Другой подход к конкурентности — **Actor Model**.
Это не про "потоки", а про "объекты, которые общаются письмами".

  * **Actor:** Объект, у которого есть скрытое состояние (state) и почтовый ящик (mailbox).
  * **Message Passing:** Вы не вызываете методы актора. Вы посылаете ему сообщение `actor ! "Hello"`.
  * **No Locks:** Актор обрабатывает сообщения по одному (Single Threaded illusion). Внутри обработки сообщения вам не нужны `synchronized`, так как никто другой не может трогать стейт в этот момент.

> *Примечание:* После смены лицензии Akka, сообщество поддерживает Open Source форк — **Apache Pekko**.

-----

### Итог раздела 10

1.  **`Future`** — база. Используйте для простых асинхронных задач. Работает через коллбэки, но мы прячем их за `for-comprehension` (`flatMap`).
2.  **`ExecutionContext`** — обязательный неявный параметр для работы `Future` (это ваш Thread Pool).
3.  **Избегайте `Await`** — блокировка убивает смысл асинхронности.
4.  **ZIO / Cats Effect** — промышленный стандарт для сложной конкурентности. Используют "зеленые потоки" (Fibers) и позволяют писать асинхронный код как обычный императивный, с гарантированным управлением ресурсами.

-----