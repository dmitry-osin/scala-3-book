# Часть 8: Продвинутый Java Interop

## Совместная жизнь с Java

Scala создавалась так, чтобы иметь **бесшовную совместимость** с Java. Вы можете использовать *любую* Java-библиотеку (Spring, Hibernate, Kafka Client) прямо в Scala коде. Однако, поскольку у Scala свои коллекции и система типов, есть места "стыковки", о которых нужно знать.

### 8.1. Конвертация коллекций

Это сценарий №1. У вас есть Java-метод, возвращающий `java.util.List<String>`, а вы хотите работать с ним как с `scala.List[String]` (делать `map`, `filter` и т.д.).

В Scala 2.13+ и Scala 3 стандартный способ — это объект **`scala.jdk.CollectionConverters`**.

```scala
import java.util.{ArrayList, HashMap}
// Магический импорт, добавляющий extension methods .asJava и .asScala
import scala.jdk.CollectionConverters._ 

// --- SCENARIO 1: Java -> Scala ---
val javaList = new ArrayList[String]()
javaList.add("A")
javaList.add("B")

// Превращаем в Scala Buffer (мутабельный список, обертка над Java List)
val scalaBuffer = javaList.asScala 

// Превращаем в иммутабельный Scala List (копирование данных!)
val scalaList = javaList.asScala.toList 

// Теперь доступен весь FP API
scalaList.map(_.toLowerCase)


// --- SCENARIO 2: Scala -> Java ---
val scalaMap = Map("key" -> "value")

// Превращаем в java.util.Map (для передачи в Java API)
val javaMap = scalaMap.asJava

// ВНИМАНИЕ:
// scalaMap.asJava возвращает "View" (представление).
// Если Java-код попытается сделать javaMap.put(..), упадет UnsupportedOperationException,
// потому что исходная Scala Map иммутабельна.
// Если нужен изменяемый Java Map, копируйте: new HashMap(scalaMap.asJava)
```

### 8.2. Лямбды и SAM (Functional Interfaces)

Java 8 ввела SAM (Single Abstract Method) интерфейсы (`Runnable`, `Callable`, `Predicate`).
Scala 3 поддерживает **автоматическую конвертацию** лямбд Scala в SAM интерфейсы Java.

```scala
// Java метод: public void executeTask(Runnable r) { ... }
def executeTask(r: Runnable): Unit = r.run()

// Scala вызов:
// Компилятор видит, что executeTask ждет Runnable (метод run: () -> void).
// Он автоматически превращает лямбду () => ... в Runnable.
executeTask(() => println("Running!"))
```

**Нюанс с `Void` vs `Unit`:**
В Java `Void` — это тип (хоть и странный), а `void` — отсутствие типа.
В Scala `Unit` — это реальный объект `()`.

Обычно это прозрачно, но иногда при работе с дженериками (например `CompletableFuture<Void>`) приходится писать:

```scala
import java.util.concurrent.CompletableFuture

// Java ждет Void? Возвращаем null (так как Void instace - это null в Java мире)
val future: CompletableFuture[Void] = 
  CompletableFuture.supplyAsync(() => {
    println("Async work")
    null: Void 
  })
```

### 8.3. Checked Exceptions

В Scala **нет проверяемых исключений** (Checked Exceptions).
Компилятор Scala не заставит вас писать `try-catch` или `throws`, даже если вы вызываете Java-метод, который объявляет `throws IOException`.

Это палка о двух концах: код чище, но можно забыть обработать ошибку.

**Как с этим жить (Best Practice):**
Используйте `Try` для оборачивания вызовов Java-методов.

```scala
import java.io.{File, FileInputStream}
import scala.util.Try

val file = new File("config.txt")

// Java заставила бы писать try-catch здесь. Scala - нет.
// Опасно: это может упасть в Runtime.
// val stream = new FileInputStream(file) 

// Безопасно: Оборачиваем в Try
val maybeStream = Try(new FileInputStream(file))

maybeStream match
  case scala.util.Success(stream) => /* работаем */
  case scala.util.Failure(ex)     => println("File not found")
```

**Аннотация `@throws` (Scala -\> Java):**
Если вы пишете библиотеку на Scala, которую будут вызывать из Java, и вы хотите, чтобы Java-компилятор заставлял пользователя ловить исключение, используйте аннотацию.

```scala
import java.io.IOException

class ScalaReader:
  @throws[IOException] // Добавляет 'throws IOException' в байт-код
  def read(): String = throw new IOException("Boom")
```

### 8.4. Ключевые слова (Escaping)

Иногда в Java методах используются имена, которые являются ключевыми словами в Scala (например, `match`, `type`, `val`, `object`).
Используйте обратные кавычки **`     `**, чтобы вызвать их.

```scala
// Java: public String type() { return "JSON"; }
val obj = new JavaClass()

// obj.type() // Ошибка парсера Scala
val t = obj.`type`() // OK
```

### 8.5. Опция `Explicit Nulls` (Scala 3)

По умолчанию `String` из Java приходит в Scala как `String!` (платформенный тип), который Scala трактует как просто `String`. Но там может быть `null`.

В Scala 3 можно включить опцию компилятора `-Yexplicit-nulls`.
Тогда все ссылочные типы из Java будут видеться как `String | Null`. Вам придется явно проверять их или "кастовать".

```scala
// С включенной опцией explicit-nulls:
val javaStr: String | Null = System.getProperty("foo")

// javaStr.length // Ошибка: может быть null

// Решение:
if javaStr != null then javaStr.length
// Или extension method .nn (not null cast)
javaStr.nn.length 
```

*Примечание: Эту опцию пока используют редко из-за сложности миграции, но знать о ней полезно.*

-----

### Итог раздела 8

1.  **Коллекции:** Используйте `.asScala` для чтения и `.asJava` для передачи в Java.
2.  **Лямбды:** Scala-функции автоматически конвертируются в Java Functional Interfaces.
3.  **Exceptions:** Scala игнорирует Checked Exceptions. Оборачивайте небезопасный Java-код в `Try`.
4.  **Keywords:** Если имя метода совпадает с ключевым словом Scala, используйте кавычки: `` `method` ``.

-----