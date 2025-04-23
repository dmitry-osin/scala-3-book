### Часть 1: Основы и Синтаксис
* 1.1. Базовый синтаксис и Переменные
  * 1. Объявление переменных: `val` vs `var`
  * 2. Новый синтаксис: Отступы (Significant Indentation)
  * 3. Top-level Definitions
  * 4. Строки и Интерполяция
    * s-interpolator (Substitution)
    * f-interpolator (Formatting)
    * raw-interpolator
    * Multiline Strings (Многострочные строки)
  * Итоговое сравнение (Java -> Scala)
* 1.2. Система типов (Basics)
  * 1. Единая иерархия: `Any`
    * A. `AnyVal` (Аналог примитивов)
    * B. `AnyRef` (Аналог `java.lang.Object`)
  * 2. `Unit` vs `void`
  * 3. Нижние типы: `Null` и `Nothing`
    * `Null`
    * `Nothing`
  * 4. Type Inference (Вывод типов)
  * Итог раздела 1.2
* 1.3. Управление потоком (Control Structures)
  * 1. `if` / `else` — это выражение
  * 2. Циклы и For-Comprehensions
    * `while`
    * `for` — это не цикл
  * 3. Pattern Matching (`match`) — Switch на стероидах
  * Итог раздела 1.3

### Часть 2: Объектно-Ориентированное Программирование
* 2.1. Классы и Объекты
  * 1. Классы и Первичный конструктор
  * 2. Objects (Синглтоны)
  * 3. Companion Objects (Компаньоны)
  * 4. Метод `apply`: Магия отсутствия `new`
  * Итог раздела 2.1
* 2.2. Case Classes & Enums (Моделирование данных)
  * 1. Case Classes (Умные DTO)
    * Метод `copy` (Замена Сеттеров)
  * 2. Enums и ADT (Алгебраические Типы Данных)
    * А. Простой Enum (как в Java)
    * Б. Параметризованный Enum (как в Java)
    * В. ADT (Sum Types) — The Game Changer
  * 3. Sealed Traits (Классический подход)
  * Итог раздела 2.2
* 2.3. Трейты (Traits)
  * 1. Трейты как Интерфейсы
  * 2. Трейты со Состоянием (State)
  * 3. Множественное наследование и Mixins
  * 4. Проблема Ромба и Линеаризация (Linearization)
  * 5. Параметры трейтов (Trait Parameters) — Scala 3 Feature
  * Итог раздела 2.3
* 2.4. Модификаторы доступа и наследования
  * 1. Модификаторы доступа (Visibility)
    * Scoped Private (`private[x]`)
  * 2. Модификаторы наследования (Scala 3)
    * A. `final` (Как в Java)
    * B. `sealed` (Изолированный)
    * C. `open` (Новинка Scala 3)
  * Итог раздела 2.4

### Часть 3: Функциональное Программирование (FP Core)
* 3.1. Функции как объекты первого класса
  * 1. Типы функций (Function Types)
  * 2. Анонимные функции (Лямбды)
    * Placeholder Syntax (`_`) — Сахар
  * 3. Функции высшего порядка (HOF)
  * 4. Методы (`def`) vs Функции (`val`)
  * 5. Каррирование (Currying) и Множественные списки параметров
  * Итог раздела 3.1
* 3.2. Работа с коллекциями (Immutable Collections)
  * 1. Иерархия и основные типы
    * A. `List` (Связанный список)
    * B. `Vector` (Замена ArrayList)
    * C. `Set` и `Map`
  * 2. Операции: Богатый API
  * 3. flatMap (Уплощение)
  * 4. Свертка: foldLeft
  * 5. Конструктор списка (`::`) и операторы
  * 6. LazyList (Аналог Java Stream)
  * 7. Java Converters (Интероп)
  * Итог раздела 3.2
* 3.3. Pattern Matching (Сопоставление с образцом)
  * 1. Основы и Типизированные паттерны
  * 2. Деконструкция Case Classes (Deep Matching)
  * 3. Guards (Условия в паттернах)
  * 4. Паттерны в списках (Recursion Friendly)
  * 5. Sealed Trait Exhaustiveness Check
  * 6. Unapply (Магия под капотом)
  * 7. Pattern Matching не только в `match`
  * Итог раздела 3.3
* 3.4. Обработка ошибок без исключений
  * 1. `Option[T]` — Замена Null
  * 2. `Try[T]` — Изоляция исключений
  * 3. `Either[L, R]` — Логические ошибки
  * 4. For-Comprehension с Монадами (Happy Path)
  * Итог раздела 3.4

### Часть 4: Контекстные Абстракции (Implicits 2.0)
  * 4.1. Given и Using (DI на уровне компилятора)
    * 1. `given` (Провайдер)
    * 2. `using` (Потребитель)
  * 4.2. Extension Methods (Методы расширения)
  * 4.3. Паттерн Type Class (Тайпклассы)
  * 4.4. Scala 2 Legacy (Словарь переводчика)
  * Итог раздела 4

### Часть 5: Продвинутая система типов (Application Level)
* 5.1. Дженерики и Вариантность
  * 1. Инвариантность (`[T]`) — Как в Java
  * 2. Ковариантность (`[+T]`) — Producer
  * 3. Контравариантность (`[-T]`) — Consumer
* 5.2. Алгебра типов (Scala 3)
  * 1. Union Types (Объединение `|`) — "ИЛИ"
  * 2. Intersection Types (Пересечение `&`) — "И"
* 5.3. Opaque Type Aliases (Zero-cost Wrappers)
  * Итог раздела 5

### Часть 6: Метапрограммирование (Light)
* 6.1. Inline (Встраивание кода)
  * 1. Оптимизация производительности
  * 2. `inline` параметры
  * 3. Compile-time Logic (`inline match`)
* 6.2. Type Class Derivation (Автогенерация кода)
  * Пример: JSON Encoder
  * Как это работает?
  * Итог раздела 6

### Часть 7: Инфраструктура и Сборка (sbt)
* 7.1. Структура проекта
* 7.2. Файл `build.sbt`
* 7.3. Управление зависимостями (`%` vs `%%`)
    * Синтаксис:
* 7.4. Основные команды (Interactive Mode)
    * Continuous Execution (`~`)
  * Итог раздела 7

### Часть 8: Продвинутый Java Interop
* Совместная жизнь с Java
  * 8.1. Конвертация коллекций
  * 8.2. Лямбды и SAM (Functional Interfaces)
  * 8.3. Checked Exceptions
  * 8.4. Ключевые слова (Escaping)
  * 8.5. Опция `Explicit Nulls` (Scala 3)
  * Итог раздела 8

### Часть 9: Магия Типов (Library Author Level)
* 9.1. Типы высшего порядка (Higher-Kinded Types — HKT)
  * Проблема
  * Решение: `F[_]`
* 9.2. Match Types (Типы как функции) — Scala 3
* 9.3. Dependent Object Types (Зависимые типы)

### Часть 10: Многопоточность и Асинхронность
* 10.1. Futures (Стандартная библиотека)
  * 1. Создание и ExecutionContext
  * 2. Callbacks vs Combinators
  * 3. Блокировка (Await)
* 10.2. Promises (Управление Future)
* 10.3. Параллельные коллекции
* 10.4. Экосистема: ZIO и Cats Effect (The Real World)
  * Пример на ZIO (Концептуально)
* 10.5. Модель Акторов (Akka / Pekko)
  * Итог раздела 10

### Часть 11: Практические паттерны и Тестирование
* 11.1. Хвостовая рекурсия (`@tailrec`)
* 11.2. Управление ресурсами (`Using`)
* 11.3. Равенство (`==` vs `eq`)
* 11.4. Делегирование (`export`) — Scala 3
* 11.5. Тестирование (ScalaTest & Property-Based)
  * 1. Стили тестов
  * 2. Property-Based Testing (ScalaCheck)
