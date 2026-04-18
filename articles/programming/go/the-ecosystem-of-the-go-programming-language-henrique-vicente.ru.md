---
title: "The ecosystem of the Go programming language | Henrique Vicente"
slug: "the-ecosystem-of-the-go-programming-language-henrique-vicente"
source_url: "https://henvic.dev/posts/go/"
language: "ru"
tags: ["cloud computing", "concurrency", "ecosystem", "google", "programming language", "software development", "го", "гугл", "конкурентность", "кубернетес", "облачные вычисления", "разработка по", "экосистема", "язык программирования"]
summary: "This article provides a comprehensive overview of the Go programming language ecosystem, covering its origins, key characteristics, and resources for learning. Go was designed by Google engineers starting in 2007 and is now used by major tech companies and powers cloud projects like Kubernetes. The article highlights Go's stability through its Go 1 compatibility promise, its simplicity with only 25 reserved keywords, and its multi-paradigm, statically-typed nature."
---

# The ecosystem of the Go programming language | Henrique Vicente

> Go is one of the most prominent general-purpose programming languages nowadays. Google, Apple, Microsoft, Amazon, and Adobe, to name a few, have been using the language extensively. It’s the language of choice behind multiple cloud computing projects such as Kubernetes, and it’s steadily expanding towards numerous areas of software development. In this article, you'll find resources to learn about Go and its ecosystem.

# Экосистема языка программирования Go | Henrique Vicente

Go — один из наиболее известных языков программирования общего назначения в наши дни. Google, Apple, Microsoft, Amazon и Adobe, если называть лишь некоторых, активно используют этот язык. Это язык, лежащий в основе множества проектов облачных вычислений, таких как Kubernetes, и он неуклонно расширяется в многочисленные области разработки программного обеспечения. В этой статье вы найдёте ресурсы для изучения Go и его экосистемы.

# Экосистема языка программирования Go

Понедельник, 22 марта 2021 года.

Go — один из наиболее известных языков программирования общего назначения в наши дни.
Google, Apple, Microsoft, Amazon и Adobe,[если называть лишь некоторых](https://go.dev/wiki/GoUsers), активно используют этот язык.
Это язык, лежащий в основе множества проектов облачных вычислений, таких как[Kubernetes](https://kubernetes.io/), и он неуклонно расширяется в многочисленные области разработки программного обеспечения.
В этой статье вы найдёте ресурсы для изучения Go и его экосистемы.

Если вы хотите узнать, как люди используют Go, ознакомьтесь с[результатами опроса разработчиков Go за 2020 год](https://blog.golang.org/survey2020-results).

[![Gopher](/img/posts/go/go-logo-blue.svg)](https://golang.org/)

Читайте также:[Назад к основам: написание приложения с использованием Go и PostgreSQL](/posts/go-postgres/)и[Мои ошибки в Go](/posts/my-go-mistakes/).Краткая справкаПарадигмаМногопарадигменный: преимущественно императивный и конкурентный.Разработан[Робертом Гризмером](https://en.wikipedia.org/wiki/Robert_Griesemer),[Робом Пайком](https://en.wikipedia.org/wiki/Rob_Pike)и[Кеном Томпсоном](https://en.wikipedia.org/wiki/Ken_Thompson).[Расс Кокс](https://swtch.com/~rsc/)и[Иэн Лэнс Тейлор](https://airs.com/ian/)быстро присоединились к ним.Спонсируется[Google](https://www.google.com/)ДатыРазработка началась в конце 2007 года; публично объявлен[10 ноября 2009 года](https://opensource.googleblog.com/2009/11/hey-ho-lets-go.html)командой Go.Под влиянием языковC, Pascal, Modula-2, Oberon-2, CSP, Occam, Newsqueak, Limbo, Alef, BCPL, Smalltalk, APL и др.ТипизацияВыводимая, статическая, строгая, структурная.Известен какСовременный, читаемый, лаконичный, со сборкой мусора, быстрой компиляцией, статической компоновкой.Сайт[golang.org](https://golang.org/)Цикл выпуска[Мажорный релиз каждые 6 месяцев](https://go.dev/wiki/Go-Release-Cycle)Основные материалы[Effective Go](https://golang.org/doc/effective_go),[Code Review Comments](https://go.dev/wiki/CodeReviewComments),[Спецификация](https://golang.org/ref/spec)и[FAQ](https://golang.org/doc/faq)

## Hello World на Go

```
`123456789`
```

```
`packagemainimport("fmt")funcmain() {fmt.Println("Hello, playground")}`
```

[Запустите этот код на Go Playground](https://play.golang.org/)

> 

Я купил Intel NUC 10-го поколения и установил гипервизор VMware ESXi, FreeBSD, FreeNAS, Clear Linux и другое, чтобы использовать в качестве домашнего сервера, запускать контейнеры, делать резервные копии данных и т.д. :)

Делюсь своим опытом здесь...[https://t.co/gscoxPDuTa](https://t.co/gscoxPDuTa)— Henrique Vicente (@henriquev)[20 апреля 2020 года](https://twitter.com/henriquev/status/1252360422683897856?ref_src=twsrc%5Etfw)

## Стабильная платформа

Go 1 имеет обещание совместимости на уровне исходного кода с целью создания стабильной платформы для роста программ и проектов, созданных с использованием языка:

> 

Предполагается, что программы, написанные в соответствии со спецификацией Go 1, будут продолжать корректно компилироваться и выполняться, без изменений, на протяжении всего срока действия этой спецификации. В какой-то неопределённый момент может появиться спецификация Go 2, но до тех пор программы на Go, которые работают сегодня, должны продолжать работать даже по мере появления будущих «точечных» релизов Go 1 (Go 1.1, Go 1.2 и т.д.).

[Go 1 и будущее программ на Go](https://golang.org/doc/go1compat)

Обещание*go1compat*от команды Go заслуживает особого внимания в мире, где большинство языков стремительно выпускают мажорные версии с критическими изменениями и постоянно меняющимися API почти ежегодно. Я настоятельно рекомендую прочитать их документ о совместимости, чтобы понять, каких ожиданий вы можете придерживаться и как они могут применяться к таким темам, как ошибки, ошибки спецификации, проблемы безопасности, использование структурных литералов без ключей и пакет[unsafe](https://pkg.go.dev/unsafe).

## Простой язык

Обратившись к[спецификации](https://golang.org/ref/spec), вы обнаружите, что в Go всего 25[зарезервированных ключевых слов](https://en.wikipedia.org/wiki/Reserved_word).

```
`12345`
```

```
`break        default      func         interface    selectcase         defer        go           map          structchan         else         goto         package      switchconst        fallthrough  if           range        typecontinue     for          import       return       var`
```

Вы также обнаружите, что это лаконичный язык с регулярным синтаксисом. Фактически, одной из целей, которые команда Go преследовала при его разработке, было[повышение производительности разработки программного обеспечения в масштабе](https://talks.golang.org/2012/splash.article)в Google.ВлияниеСинтаксис операторов и выраженийCСинтаксис объявленийPascalПакетыModula-2, Oberon-2КонкурентностьCSP, Occam, Newsqueak, Limbo, AlefПравило точки с запятойBCPLМетодыSmalltalk<-, :=NewsqueakiotaAPLУроки хорошего и плохогоC++, C#, Java, JavaScript, LISP, Python, Scala и др.

Источник:[Hello, Gophers!](https://talks.golang.org/2014/hellogophers.slide)

## Обучение

[Effective Go](https://golang.org/doc/effective_go),[Code Review Comments](https://go.dev/wiki/CodeReviewComments)и[Спецификация](https://golang.org/ref/spec)— обязательные к прочтению документы, если вы хотите серьёзно заниматься Go.
Я всегда рекомендую всем, кто использует язык, следовать рекомендациям**Effective Go**и**Code Review Comments**ради согласованности — даже когда не на 100% убеждён в них.

В конце 2019 года команда Go запустила сайт[go.dev](https://go.dev/) — *центр для пользователей Go, предоставляющий централизованные и тщательно отобранные ресурсы со всей экосистемы Go*. Перейдите на[learn.go.dev](https://learn.go.dev/), чтобы увидеть список**учебных ресурсов**с разнообразными подходами и тематическими направлениями.

Я начал изучать Go шесть лет назад и в основном использовал**официальную документацию**,**A Tour of Go**и**Go by Example**для изучения языка.
Независимо от того, являетесь ли вы опытным разработчиком или новичком в программировании, Go — это увлекательный язык для изучения, а сообщество дружелюбно и уважительно.

### Руководства для быстрого старта

- [Learn Go with Tests](https://quii.gitbook.io/learn-go-with-tests/)
- [A Tour of Go](https://tour.golang.org/)
- [Go by Example](https://gobyexample.com/)
- [Learn Go: The complete course](https://www.karanpratapsingh.com/blog/learn-go-the-complete-course)

### Книги

- [The Go Programming Language](https://amzn.to/2ONS33T)([сайт](https://www.gopl.io/)) написана[Аланом А. А. Донованом](https://alandonovan.net/)и[Брайаном У. Керниганом](https://www.cs.princeton.edu/~bwk/)(соавтором[The C Programming Language](https://amzn.to/3qFOpX6)с[Деннисом Ритчи](https://www.bell-labs.com/usr/dmr/www/)и[The Unix Programming Environment](https://amzn.to/3rJTGyk)с[Робом Пайком](http://www.herpolhode.com/rob/))
- Для краткого и всестороннего руководства попробуйте[Go in Action](https://www.manning.com/books/go-in-action)([онлайн-версия](https://livebook.manning.com/book/go-in-action/)и[на Amazon](https://amzn.to/2OfIbjR)) авторства[Билла Кеннеди](https://twitter.com/goinggodotnet)и[Брайана Кетелсена](https://www.brian.dev/)(известного как соорганизатор GopherCon)
- [Learning Go: An Idiomatic Approach to Real-World Go Programming](https://amzn.to/2QmB89s)авторства[Джона Боднера](https://twitter.com/jonbodner)([опубликовано O'Reilly](https://www.oreilly.com/library/view/learning-go/9781492077206/))
- [Practical Go Lessons](https://www.practical-go-lessons.com/)авторства[Максимильена Андиля](https://twitter.com/maximilienald)

### Статьи, учебники, доклады, мнения и т.д.

- [Go wiki](https://go.dev/wiki/)
- [Доклады Go](https://talks.golang.org/)
- [Модель памяти Go](https://golang.org/ref/mem)
- [Детектор гонок данных](https://golang.org/doc/articles/race_detector)
- [research!rsc](https://research.swtch.com/)Расса Кокса
- [Статьи](https://peter.bourgon.org/articles/)и[доклады](https://peter.bourgon.org/talks/)[Питера Бургона](https://peter.bourgon.org/)
- [Practical Go](https://dave.cheney.net/practical-go)и[High Performance Go](https://dave.cheney.net/high-performance-go-workshop/gophercon-2019.html)[Дейва Чейни](https://dave.cheney.net/)
- [Доклад Writing Accessible Go на GopherCon 2018](https://www.youtube.com/watch?v=cVaDY0ChvOQ)([слайды](https://www.juliaferraioli.com/presos/writing-accessible-go/))[Джулии Феррайоли](https://www.juliaferraioli.com/)
- [Rust vs. Go: Why They're Better Together](https://thenewstack.io/rust-vs-go-why-theyre-better-together/)
- [GopherCon 2018: Bryan C. Mills - Rethinking Classical Concurrency Patterns](https://www.youtube.com/watch?v=5zXAHh5tJqQ)([слайды](https://drive.google.com/file/d/1nPdvhB0PutEJzdCq5ms6UI58dp50fcAN/view)и[транскрипт](https://about.sourcegraph.com/go/gophercon-2018-rethinking-classical-concurrency-patterns/))
- [TutorialEdge Go Development](https://tutorialedge.net/golang/)и[курс](https://tutorialedge.net/course/golang/)
- [Darker Corners of Go](https://rytisbiel.com/2021/03/06/darker-corners-of-go/)[Ритиса Биеля](https://rytisbiel.com/)

### Обучение и воркшопы

- Многие конференции, такие как[GopherCon](https://gophercon.com/), предлагают практические воркшопы до или после основного мероприятия.
- [Ultimate Go](https://www.ardanlabs.com/ultimate-go/) — воркшоп от консалтинговой компании[Ardan Labs](https://www.ardanlabs.com/)[Билла Кеннеди](https://twitter.com/goinggodotnet), который многие высоко оценивают!

## Сообщество

Популярные каналы общения о языке включают:

- [Go Forum](https://forum.golangbridge.org/)
- [Gophers Slack](https://invite.slack.golangbridge.org/)
- [Список общих обсуждений golang-nuts](https://groups.google.com/g/golang-nuts)
- Хэштег[#golang](https://twitter.com/hashtag/golang)в Twitter
- [Сообщество Go на Reddit](https://reddit.com/r/golang)
- IRC-канал[#go-nuts](https://freenode.logbot.info/go-nuts/)на[Libera Chat](https://libera.chat/)) (вам понад
