---
title: "🚀 Visualizing memory management in Golang"
slug: "rocket-visualizing-memory-management-in-golang"
source_url: "https://deepu.tech/memory-management-in-golang/"
language: "ru"
tags: ["garbage collection", "golang", "go runtime", "memory allocation", "memory management", "stack heap", "выделение памяти", "сборка мусора", "среда выполнения go", "стек и куча", "управление памятью"]
summary: "This article explores how the Go (Golang) programming language manages memory, covering its internal memory structures including the Page Heap (mheap) and Stack. It explains Go's memory allocation strategies and garbage collection mechanisms, noting that as a statically typed, compiled language, Go embeds a small runtime in its binaries to handle these features. The piece is part of a broader series comparing memory management across modern programming languages."
publish_date: "2020-02-16"
---

# 🚀 Visualizing memory management in Golang

> Let us take a closer look at how Golang manages memory.

# 🚀 Визуализация управления памятью в Golang

Давайте подробнее рассмотрим, как Golang управляет памятью.

&lt;link href="https://fonts.googleapis.com/css?family=Righteous%7CMerriweather:400" rel="stylesheet"&gt;&lt;link href="https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,100;0,300;0,400;0,500;0,700;0,900;1,100;1,300;1,400;1,500;1,700;1,900&amp;display=swap" rel="stylesheet"&gt;&lt;link rel="stylesheet" href="https://use.fontawesome.com/releases/v6.7.1/css/all.css" crossorigin="anonymous"&gt;

[

## **Содержание

](#)

### Краткое содержание

- [Внутренняя структура памяти Go](#go-internal-memory-structure)

- [Куча страниц (`mheap`)](#page-heapmheap)
- [Стек](#stack)
- [Использование памяти в Go (Стек vs Куча)](#go-memory-usage-stack-vs-heap)
- [Управление памятью в Go](#go-memory-management)

- [Выделение памяти](#memory-allocation)
- [Сборка мусора](#garbage-collection)
- [Заключение](#conclusion)
- [Ссылки](#references)

Поделиться

- 

Instance:Share**
- [**](https://twitter.com/intent/tweet?text=🚀 Visualizing memory management in Golang by @deepu105 &url=https://deepu.tech/memory-management-in-golang/)
- [**](https://www.linkedin.com/shareArticle?mini=true&url=https://deepu.tech/memory-management-in-golang/)
- [**](https://news.ycombinator.com/submitlink?u=https://deepu.tech/memory-management-in-golang/&t=🚀 Visualizing memory management in Golang)
- [**](https://www.reddit.com/submit?url=https://deepu.tech/memory-management-in-golang/&title=🚀 Visualizing memory management in Golang)
- [**](https://facebook.com/sharer.php?u=https://deepu.tech/memory-management-in-golang/)

# 🚀 Визуализация управления памятью в Golang

![🚀 Визуализация управления памятью в Golang](/assets/images/placeholder.jpg)

![Deepu K Sasidharan](/assets/images/placeholder.jpg)[Deepu K Sasidharan](https://www.deepu.tech)[**Подписаться](https://mastodon.social/@deepu105)|17 февраля 2020|10 минут чтения|

- 

Instance:Share**
- [**](https://twitter.com/intent/tweet?text=🚀 Visualizing memory management in Golang by @deepu105 &url=https://deepu.tech/memory-management-in-golang/)
- [**](https://www.linkedin.com/shareArticle?mini=true&url=https://deepu.tech/memory-management-in-golang/)
- [**](https://news.ycombinator.com/submitlink?u=https://deepu.tech/memory-management-in-golang/&t=🚀 Visualizing memory management in Golang)
- [**](https://www.reddit.com/submit?url=https://deepu.tech/memory-management-in-golang/&title=🚀 Visualizing memory management in Golang)
- [**](https://facebook.com/sharer.php?u=https://deepu.tech/memory-management-in-golang/)

**Это часть моей серии «Управление памятью»**

- [🚀 Демистификация управления памятью в современных языках программирования](/memory-management-in-programming/)
- [🚀 Визуализация управления памятью в JVM (Java, Kotlin, Scala, Groovy, Clojure)](/memory-management-in-jvm/)
- [🚀 Визуализация управления памятью в движке V8 (JavaScript, NodeJS, Deno, WebAssembly)](/memory-management-in-v8/)
- **🚀 Визуализация управления памятью в Golang**
- [🚀 Визуализация управления памятью в Rust](/memory-management-in-rust/)
- [Предотвращение утечек памяти в NodeJS: лучшие практики для повышения производительности](/avoiding-memory-leaks-in-nodejs/)

В этой многочастной серии я стремлюсь демистифицировать концепции управления памятью и подробнее рассмотреть управление памятью в некоторых современных языках программирования. Надеюсь, серия даст вам некоторое представление о том, что происходит под капотом этих языков с точки зрения управления памятью.

В этой главе мы рассмотрим управление памятью в языке программирования **[Go](https://golang.org/)** (Golang). Go — это статически типизированный и компилируемый язык, как C/C++ и Rust. Поэтому Go не требует виртуальной машины, а бинарные файлы приложений Go включают небольшую встроенную среду выполнения для обеспечения таких возможностей языка, как сборка мусора, планирование и параллелизм.

Если вы не читали [первую часть](https://deepu.tech/memory-management-in-programming/) этой серии, пожалуйста, прочитайте её сначала, так как там я объяснил разницу между памятью стека и кучи, что будет полезно для понимания этой главы.

> 

Этот пост основан на официальной реализации Go 1.13 по умолчанию, и детали концепций могут измениться в будущих версиях Go

# Внутренняя структура памяти Go

Сначала давайте посмотрим, какова внутренняя структура памяти Go.

> 

Среда выполнения Go планирует выполнение горутин (`G`) на логических процессорах (`P`). Каждый `P` имеет машину (`M`). Мы будем использовать `P`, `M` и `G` на протяжении всего поста. Если вы не знакомы с планировщиком Go, сначала прочитайте [Go scheduler: Ms, Ps & Gs](https://www.ardanlabs.com/blog/2018/08/scheduling-in-go-part2.html).

![Планировщик Go](https://i.imgur.com/wThLAbQ.png)

Каждому процессу программы Go операционная система (ОС) выделяет некоторую виртуальную память — это общая память, к которой процесс имеет доступ. Фактическая память, используемая в рамках виртуальной памяти, называется **резидентным набором**. Это пространство управляется внутренними конструкциями памяти, как показано ниже:

![Структура памяти Go](https://i.imgur.com/vFtq3uj.png)

Это упрощённое представление, основанное на внутренних объектах, используемых Go. В действительности Go делит и группирует память на страницы, как описано в [этой замечательной статье](https://blog.learngoprogramming.com/a-visual-guide-to-golang-memory-allocator-from-ground-up-e132258453ed).

Это существенно отличается от структуры памяти, которую мы видели в предыдущих главах для [JVM](https://deepu.tech/memory-management-in-jvm/) и [V8](https://deepu.tech/memory-management-in-v8/). Как видите, здесь нет поколенческой памяти. Основная причина этого — [**TCMalloc**](http://goog-perftools.sourceforge.net/doc/tcmalloc.html) (Thread-Caching Malloc), по образцу которого был создан собственный аллокатор памяти Go.

Давайте рассмотрим различные конструкции:

## Куча страниц (`mheap`)

Здесь Go хранит динамические данные (любые данные, размер которых не может быть вычислен во время компиляции). Это самый большой блок памяти, и именно здесь происходит **сборка мусора (GC)**.

Резидентный набор разделён на страницы по 8 КБ каждая и управляется одним глобальным объектом `mheap`.

> 

Большие объекты (размером > 32 КБ) выделяются непосредственно из `mheap`. Такие крупные запросы требуют центральной блокировки, поэтому в любой момент времени может обслуживаться запрос только одного `P`.

`mheap` управляет страницами, сгруппированными в различные конструкции:

- 

**mspan**: `mspan` — это наиболее базовая структура, управляющая страницами памяти в `mheap`. Это двусвязный список, содержащий адрес начальной страницы, класс размера спана и количество страниц в спане. Как и TCMalloc, Go делит страницы памяти на блоки 67 различных классов по размеру, начиная с 8 байт и до 32 килобайт, как показано на изображении ниже

![](https://i.imgur.com/IxjG2aF.png)

Каждый спан существует в двух экземплярах: один для объектов с указателями (классы **scan**) и один для объектов без указателей (классы **`noscan`**). Это помогает при сборке мусора, так как спаны `noscan` не нужно обходить в поисках живых объектов.
- 

**mcentral**: `mcentral` группирует спаны одного класса размера. Каждый `mcentral` содержит два `mspanList`:

- **empty**: Двусвязный список спанов без свободных объектов или спанов, кэшированных в `mcache`. Когда спан здесь освобождается, он перемещается в список nonempty.
- **non-empty**: Двусвязный список спанов со свободным объектом. Когда из `mcentral` запрашивается новый спан, он берётся из списка nonempty и перемещается в список empty.

Когда в `mcentral` нет свободных спанов, он запрашивает новый набор страниц из `mheap`.
- 

**arena**: Память кучи растёт и уменьшается по мере необходимости в рамках выделенной виртуальной памяти. Когда требуется больше памяти, `mheap` извлекает её из виртуальной памяти в виде блока размером 64 МБ (для 64-битных архитектур), называемого `arena`. Здесь страницы отображаются на спаны.
- 

**mcache**: Это очень интересная конструкция. `mcache` — это кэш памяти, предоставляемый `P` (логическому процессору) для хранения небольших объектов (размером <= 32 КБ). Хотя это напоминает стек потока, он является частью кучи и используется для динамических данных. `mcache` содержит спаны типов `scan` и `noscan` для всех классов размеров. Горутины могут получать память из `mcache` без блокировок, поскольку `P` может иметь только одну `G` в каждый момент времени. Следовательно, это более эффективно. `mcache` запрашивает новые спаны из `mcentral` при необходимости.

## Стек

Это область памяти стека, и для каждой горутины (`G`) существует свой стек. Здесь хранятся статические данные, включая фреймы функций, статические структуры, примитивные значения и указатели на динамические структуры. Это не то же самое, что `mcache`, который назначается `P`.

---

# Использование памяти в Go (Стек vs Куча)

Теперь, когда мы разобрались с организацией памяти, давайте посмотрим, как Go использует стек и кучу при выполнении программы.

Воспользуемся приведённой ниже программой на Go. Код не оптимизирован для корректности, поэтому игнорируйте такие проблемы, как ненужные промежуточные переменные и тому подобное — основное внимание уделяется визуализации использования памяти стека и кучи.

```
`

```
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
```

```
packagemainimport"fmt"typeEmployeestruct{namestringsalaryintsalesintbonusint}constBONUS_PERCENTAGE=10funcgetBonusPercentage(salaryint)int{percentage:=(salary*BONUS_PERCENTAGE)/100returnpercentage}funcfindEmployeeBonus(salary,noOfSalesint)int{bonusPercentage:=getBonusPercentage(salary)bonus:=bonusPercentage*noOfSalesreturnbonus}funcmain(){varjohn=Employee{"John",5000,5,0}john.bonus=findEmployeeBonus(john.salary,john.sales)fmt.Println(john.bonus)}
```

`
```

Одно из главных отличий Go от многих языков со сборкой мусора состоит в том, что многие объекты выделяются непосредственно в стеке программы. Компилятор Go использует процесс, называемый [анализом выхода](https://www.ardanlabs.com/blog/2017/05/language-mechanics-on-escape-analysis.html), для поиска объектов, время жизни которых известно во время компиляции, и размещает их в стеке, а не в куче со сборкой мусора. Во время компиляции Go выполняет анализ выхода, чтобы определить, что может попасть в стек (статические данные), а что должно попасть в кучу (динамические данные). Мы можем увидеть эти детали во время компиляции, запустив `go build` с флагом `-gcflags '-m'`. Для приведённого выше кода вывод будет примерно следующим:

```
`

```
1
2
3
4
5
6
7
8
9
10
