# Часть 11: Практические паттерны и Тестирование

## 11.1. Хвостовая рекурсия (`@tailrec`)

В FP мы редко используем `while`. Мы используем рекурсию. Но в Java рекурсия опасна переполнением стека.
Scala компилятор умеет оптимизировать **хвостовую рекурсию** (когда рекурсивный вызов — это *последнее* действие функции) в обычный цикл `while` на уровне байт-кода.

Аннотация `@tailrec` гарантирует, что оптимизация сработала. Если нет — будет ошибка компиляции.

```scala
import scala.annotation.tailrec

// Обычная рекурсия (ОПАСНО)
// 1 + sum(99) — последнее действие это сложение, а не вызов.
// Стек растет: 1 + (2 + (3 + ...))
def sumUnsafe(n: Int): Int = 
  if n == 0 then 0 else n + sumUnsafe(n - 1)

// Хвостовая рекурсия (БЕЗОПАСНО)
// Мы используем аккумулятор.
def sumSafe(n: Int): Int =
  @tailrec
  def loop(current: Int, acc: Int): Int =
    if current == 0 then acc
    else loop(current - 1, acc + current) // Вызов loop — это последнее действие!
  
  loop(n, 0)

// sumSafe(1000000) // Работает, не падает, память O(1)
```

-----

## 11.2. Управление ресурсами (`Using`)

В Java есть `try-with-resources`. В Scala 2.13+ / 3 появился объект `Using`.
Он работает с любым объектом, реализующим `AutoCloseable`.

```scala
import scala.util.{Using, Try}
import java.io.{BufferedReader, FileReader}

val lines: Try[List[String]] = Using(new BufferedReader(new FileReader("file.txt"))) { reader =>
  // Внутри этого блока ресурс открыт
  // Iterator.continually читает, пока не null
  Iterator.continually(reader.readLine()).takeWhile(_ != null).toList
}

// Когда блок заканчивается (или падает), reader.close() вызывается автоматически.
// Результат обернут в Try, так как закрытие или чтение может упасть.
```

-----

## 11.3. Равенство (`==` vs `eq`)

В Java:

  * `==` сравнивает ссылки (для объектов) или значения (для примитивов).
  * `.equals()` сравнивает содержимое.

В Scala:

  * **`==`** — это **всегда** сравнение содержимого\! (Оно вызывает `.equals()` под капотом, но безопасно для `null`).
  * **`eq`** — это сравнение ссылок (Reference Equality).

<!-- end list -->

```scala
val str1 = new String("Hello")
val str2 = new String("Hello")

// Java: str1 == str2 (false)
// Scala:
str1 == str2  // true (Сравнивает содержимое)
str1 eq str2  // false (Сравнивает ссылки)

// Null safety
val s: String = null
s == "test" // false (Не падает с NPE, Scala делает проверку null за вас)
```

-----

## 11.4. Делегирование (`export`) — Scala 3

В ООП мы часто используем композицию вместо наследования. Но это заставляет писать методы-делегаты.
Scala 3 вводит ключевое слово `export`, чтобы "пробросить" методы внутреннего объекта наружу.

```scala
class Printer:
  def print(s: String) = println(s)
  def scan() = println("Scanning...")

class OfficeMachine:
  val printer = new Printer()
  
  // Экспортируем метод print. Теперь у OfficeMachine есть метод print!
  // Метод scan не экспортируем.
  export printer.print

val machine = new OfficeMachine()
machine.print("Document") // Вызывает printer.print("Document")
```

-----

## 11.5. Тестирование (ScalaTest & Property-Based)

В Scala есть свои фреймворки. Самый популярный — **ScalaTest**.

### 1\. Стили тестов

ScalaTest поддерживает разные стили (BDD, TDD). Самый популярный — `AnyFlatSpec` или `AnyWordSpec`.

```scala
import org.scalatest.flatspec.AnyFlatSpec
import org.scalatest.matchers.should.Matchers

class CalculatorSpec extends AnyFlatSpec with Matchers {
  
  "A Calculator" should "add two numbers correctly" in {
    val calc = new Calculator()
    calc.add(2, 3) shouldBe 5 // DSL утверждений (Matchers)
  }
  
  it should "handle division by zero" in {
    assertThrows[ArithmeticException] {
      10 / 0
    }
  }
}
```

### 2\. Property-Based Testing (ScalaCheck)

Это то, чего обычно нет в Java. Вместо того чтобы писать `add(2, 3) == 5`, вы описываете **свойства**.
Фреймворк сам генерирует 100 случайных тестов, пытаясь сломать ваш код (например, подсовывая `0`, `Int.MaxValue`, `-1`).

```scala
import org.scalatestplus.scalacheck.ScalaCheckPropertyChecks
import org.scalatest.flatspec.AnyFlatSpec

class StringSpec extends AnyFlatSpec with ScalaCheckPropertyChecks {
  
  "Concatenation" should "always be longer than inputs" in {
    // forAll генерирует случайные строки a и b
    forAll { (a: String, b: String) =>
      (a + b).length should be >= a.length
      (a + b).length should be >= b.length
    }
  }
}
```

-----