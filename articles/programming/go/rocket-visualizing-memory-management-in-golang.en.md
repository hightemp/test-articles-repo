---
title: "🚀 Visualizing memory management in Golang"
slug: "rocket-visualizing-memory-management-in-golang"
source_url: "https://deepu.tech/memory-management-in-golang/"
language: "en"
tags: ["garbage collection", "golang", "go runtime", "memory allocation", "memory management", "stack heap", "выделение памяти", "сборка мусора", "среда выполнения go", "стек и куча", "управление памятью"]
summary: "This article explores how the Go (Golang) programming language manages memory, covering its internal memory structures including the Page Heap (mheap) and Stack. It explains Go's memory allocation strategies and garbage collection mechanisms, noting that as a statically typed, compiled language, Go embeds a small runtime in its binaries to handle these features. The piece is part of a broader series comparing memory management across modern programming languages."
publish_date: "2020-02-16"
---

# 🚀 Visualizing memory management in Golang

> Let us take a closer look at how Golang manages memory.

&lt;link href="https://fonts.googleapis.com/css?family=Righteous%7CMerriweather:400" rel="stylesheet"&gt;&lt;link href="https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,100;0,300;0,400;0,500;0,700;0,900;1,100;1,300;1,400;1,500;1,700;1,900&amp;display=swap" rel="stylesheet"&gt;&lt;link rel="stylesheet" href="https://use.fontawesome.com/releases/v6.7.1/css/all.css" crossorigin="anonymous"&gt;

[

## **TOC

](#)

### Summary

- [Go internal memory structure](#go-internal-memory-structure)

- [Page Heap(`mheap`)](#page-heapmheap)
- [Stack](#stack)
- [Go memory usage (Stack vs Heap)](#go-memory-usage-stack-vs-heap)
- [Go Memory management](#go-memory-management)

- [Memory Allocation](#memory-allocation)
- [Garbage collection](#garbage-collection)
- [Conclusion](#conclusion)
- [References](#references)

Share

- 

Instance:Share**
- [**](https://twitter.com/intent/tweet?text=🚀 Visualizing memory management in Golang by @deepu105 &url=https://deepu.tech/memory-management-in-golang/)
- [**](https://www.linkedin.com/shareArticle?mini=true&url=https://deepu.tech/memory-management-in-golang/)
- [**](https://news.ycombinator.com/submitlink?u=https://deepu.tech/memory-management-in-golang/&t=🚀 Visualizing memory management in Golang)
- [**](https://www.reddit.com/submit?url=https://deepu.tech/memory-management-in-golang/&title=🚀 Visualizing memory management in Golang)
- [**](https://facebook.com/sharer.php?u=https://deepu.tech/memory-management-in-golang/)

# 🚀 Visualizing memory management in Golang

![🚀 Visualizing memory management in Golang](/assets/images/placeholder.jpg)

![Deepu K Sasidharan](/assets/images/placeholder.jpg)[Deepu K Sasidharan](https://www.deepu.tech)[**Follow](https://mastodon.social/@deepu105)|17 Feb 2020|10 mins read|

- 

Instance:Share**
- [**](https://twitter.com/intent/tweet?text=🚀 Visualizing memory management in Golang by @deepu105 &url=https://deepu.tech/memory-management-in-golang/)
- [**](https://www.linkedin.com/shareArticle?mini=true&url=https://deepu.tech/memory-management-in-golang/)
- [**](https://news.ycombinator.com/submitlink?u=https://deepu.tech/memory-management-in-golang/&t=🚀 Visualizing memory management in Golang)
- [**](https://www.reddit.com/submit?url=https://deepu.tech/memory-management-in-golang/&title=🚀 Visualizing memory management in Golang)
- [**](https://facebook.com/sharer.php?u=https://deepu.tech/memory-management-in-golang/)

**This is part of my "Memory Management" series**

- [🚀 Demystifying memory management in modern programming languages](/memory-management-in-programming/)
- [🚀 Visualizing memory management in JVM(Java, Kotlin, Scala, Groovy, Clojure)](/memory-management-in-jvm/)
- [🚀 Visualizing memory management in V8 Engine (JavaScript, NodeJS, Deno, WebAssembly)](/memory-management-in-v8/)
- **🚀 Visualizing memory management in Golang**
- [🚀 Visualizing memory management in Rust](/memory-management-in-rust/)
- [Avoiding Memory Leaks in NodeJS: Best Practices for Performance](/avoiding-memory-leaks-in-nodejs/)

In this multi-part series, I aim to demystify the concepts behind memory management and take a deeper look at memory management in some of the modern programming languages. I hope the series would give you some insights into what is happening under the hood of these languages in terms of memory management.

In this chapter, we will look at the memory management of the**[Go](https://golang.org/)**programming language(Golang). Go is a statically typed & compiled language like C/C++ and Rust. Hence Go does not need a VM and Go application binaries include a small runtime embedded in them to take care of language features like Garbage collection, scheduling & concurrency.

If you haven’t read the[first part](https://deepu.tech/memory-management-in-programming/)of this series, please read it first as I explained the difference between the Stack and Heap memory there which would be useful to understand this chapter.

> 

This post is based on Go 1.13 default official implementation and concept details might change in the future versions of Go

# Go internal memory structure

First, let us see what the internal memory structure of Go is.

> 

Go Runtime schedules Goroutines (`G`) onto Logical Processors (`P`) for execution. Each`P`has a machine (`M`). We will use`P`,`M`&`G`throughout this post. If you’re not familiar with the Go scheduler read[Go scheduler: Ms, Ps & Gs](https://www.ardanlabs.com/blog/2018/08/scheduling-in-go-part2.html)first.

![Go Scheduler](https://i.imgur.com/wThLAbQ.png)

Each Go program process is allocated some virtual memory by the Operating System(OS), this is the total memory that the process has access to. The actual memory that is used within the virtual memory is called**Resident Set**. This space is managed by the internal memory constructs as below:

![Go Memory structure](https://i.imgur.com/vFtq3uj.png)

This is a simplified view based on the internal objects used by Go, In reality, Go divides and groups memory into pages as described in[this great article](https://blog.learngoprogramming.com/a-visual-guide-to-golang-memory-allocator-from-ground-up-e132258453ed).

This is quite different from the memory structure we saw in the previous chapters for[JVM](https://deepu.tech/memory-management-in-jvm/)and[V8](https://deepu.tech/memory-management-in-v8/). As you can see there is no generational memory here. The main reason for this is the[**TCMalloc**](http://goog-perftools.sourceforge.net/doc/tcmalloc.html)(Thread-Caching Malloc), which is what Go’s own memory allocator was modeled upon.

Let us see what the different constructs are:

## Page Heap(`mheap`)

This is where Go stores dynamic data(any data for which size cannot be calculated at compile time). This is the biggest block of memory and this is where**Garbage Collection(GC)**takes place.

The resident set is divided into pages of 8KB each and is managed by one global`mheap`object.

> 

Large objects(Object of Size > 32kb) are allocated directly from`mheap`. These large requests come at an expense of central lock, so only one`P`’s request can be served at any given point in time.

`mheap`manages pages grouped into different constructs as below:

- 

**mspan**:`mspan`is the most basic structure that manages the pages of memory in`mheap`. It’s a double-linked list that holds the address of the start page, span size class, and the number of pages in the span. Like TCMalloc, Go also divides Memory Pages into a block of 67 different classes by size starting at 8 bytes up to 32 kilobytes as in the below image

![](https://i.imgur.com/IxjG2aF.png)

Each span exists twice, one for objects with pointers (**scan**classes) and one for objects with no pointers (**`noscan`**classes). This helps during GC as`noscan`spans need not be traversed to look for live objects.
- 

**mcentral**:`mcentral`groups spans of same size class together. Each`mcentral`contains two`mspanList`:

- **empty**: Double linked list of spans with no free objects or spans that are cached in a`mcache`. When a span here is freed, it’s moved to the nonempty list.
- **non-empty**: Double linked list of spans with a free object. When a new span is requested from`mcentral`, it takes that from the nonempty list and moves it into the empty list.

When`mcentral`doesn’t have any free span, it requests a new run of pages from`mheap`.
- 

**arena**: The heap memory grows and shrinks as required within the virtual memory allocated. When more memory is needed,`mheap`pulls them from the virtual memory as a chunk of 64MB(for 64-bit architectures) called`arena`. The pages are mapped to spans here.
- 

**mcache**: This is a very interesting construct.`mcache`is a cache of memory provided to a`P`(Logical Processor) to store small objects(Object size <=32Kb). Though this resembles the thread stack, it is part of the heap and is used for dynamic data.`mcache`contains`scan`and`noscan`types of`mspan`for all class sizes. Goroutines can obtain memory from`mcache`without any locks as a`P`can have only one`G`at a time. Hence this is more efficient.`mcache`requests new spans from`mcentral`when required.

## Stack

This is the stack memory area and there is one stack per Goroutine(`G`). This is where static data including function frames, static structs, primitive values, and pointers to dynamic structs are stored. This is not the same as`mcache`which is assigned to a`P`

---

# Go memory usage (Stack vs Heap)

Now that we are clear about how memory is organized let’s see how Go uses Stack and Heap when a program is executed.

Let’s use the below Go program, the code is not optimized for correctness hence ignore issues like unnecessary intermediatory variables and such, the focus is to visualize stack and heap memory usage.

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

One major difference Go has compared to many garbage collected languages is that many objects are allocated directly on the program stack. The Go compiler uses a process called[escape analysis](https://www.ardanlabs.com/blog/2017/05/language-mechanics-on-escape-analysis.html)to find objects whose lifetime is known at compile-time and allocates them on the stack rather than in garbage-collected heap memory. During compilation, Go does the escape analysis to determine what can go into Stack(static data) and what needs to go into Heap(dynamic data). We can see these details during compilation by running`go build`with`-gcflags '-m'`flag. For the above code, it will output something like the below:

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
```

```
❯ go build -gcflags '-m' gc.go
# command-line-arguments
temp/gc.go:14:6: can inline getBonusPercentage
temp/gc.go:19:6: can inline findEmployeeBonus
temp/gc.go:20:39: inlining call to getBonusPercentage
temp/gc.go:27:32: inlining call to findEmployeeBonus
temp/gc.go:27:32: inlining call to getBonusPercentage
temp/gc.go:28:13: inlining call to fmt.Println
temp/gc.go:28:18: john.bonus escapes to heap
temp/gc.go:28:13: io.Writer(os.Stdout) escapes to heap
temp/gc.go:28:13: main []interface {} literal does not escape
<autogenerated>:1: os.(*File).close .this does not escape
```

`
```

Let us visualize this. Click on the slides and move forward/backward using arrow keys to see how the above program is executed and how the stack and heap memory is used:

&lt;a href="//speakerdeck.com/player/c237c60018de490fa71e34cef7a50f0f"&gt;&lt;img alt="Speakerdeck" class="lozad" src="{{ site.baseurl }}/assets/images/placeholder.jpg" data-src="//speakerd.s3.amazonaws.com/presentations/c237c60018de490fa71e34cef7a50f0f/slide_0.jpg"&gt;&lt;/a&gt;

*Note: If the slides look cut off at edges, then click on the title of the slide or[here](https://speakerdeck.com/deepu105/golang-memory-usage-stack-vs-heap)to open it directly in SpeakerDeck.*

As you can see:

- **Main**function is kept in a “main frame” on the Stack
- Every function call is added to the stack memory as a frame-block
- All static variables including arguments and the return value is saved within the function frame-block on the Stack
- All static values regardless of type are stored directly on the Stack. This applies to global scope as well
- All dynamic types are created on the Heap and is referenced from the Stack using Stack pointers. Objects of size less than 32Kb go to the`mcache`of the`P`. This applies to global scope as well
- The struct with static data is kept on the stack until any dynamic value is added at that point the struct is moved to the heap
- Functions called from the current function is pushed on top of the Stack
- When a function returns its frame is removed from the Stack
- Once the main process is complete, the objects on the Heap do not have any more pointers from Stack and becomes orphan

The Stack as you can see is automatically managed and is done so by the operating system rather than Go itself. Hence we do not have to worry much about the Stack. The Heap, on the other hand, is not automatically managed by the OS and since it’s the biggest memory space and holds dynamic data, it could grow exponentially causing our program to run out of memory over time. It also becomes fragmented over time slowing down applications. This is where garbage collection comes in.

---

# Go Memory management

Go’s memory management involves automatic allocation when memory is needed and garbage collection when memory is not needed anymore. It’s done by the standard library. Unlike C/C++ the developer does not have to deal with it and the underlying management done by Go is well optimized and efficient.

## Memory Allocation

Many programming languages that employ Garbage collection use a generational memory structure to make collection efficient along with compaction to reduce fragmentation. Go takes a different approach here, as we saw earlier, Go structures memory quite differently. Go employs a thread-local cache to speed up small object allocations and maintains`scan`/`noscan`spans to speed up GC. This structure along with the process avoids fragmentation to a great extent making compact unnecessary during GC. Let’s see how this allocation takes place.

Go decides the allocation process of an object based on its size and is divided into three categories:

**Tiny(size < 16B)**: Objects of size less than 16 bytes are allocated using the`mcache`’s tiny allocator. This is efficient and multiple tiny allocations are done on a single 16-byte block.

![Tiny allocation](https://i.imgur.com/Kh26oVp.gif)

**Small(size 16B ~ 32KB)**: Objects of size between 16 bytes and 32 Kilobytes are allocated on the corresponding size class(`mspan`) on`mcache`of the`P`where the`G`is running.

![Small allocation](https://i.imgur.com/PY4pZhq.gif)

In both tiny and small allocation if the`mspan`’s list is empty the allocator will obtain a run of pages from the`mheap`to use for the`mspan`. If the`mheap`is empty or has no page runs large enough then it allocates a new group of pages (at least 1MB) from the OS.

**Large(size > 32KB)**: Objects of size greater than 32 kilobytes are allocated directly on the corresponding size class of`mheap`. If the`mheap`is empty or has no page runs large enough then it allocates a new group of pages (at least 1MB) from the OS.

![Large allocation](https://i.imgur.com/uLhLZMm.gif)

*Note: You can find the above GIF images as slideshow[here](https://speakerdeck.com/deepu105/go-memory-allocation)*

## Garbage collection

Now that we know how Go allocates memory, let us see how it automatically collects the Heap memory which is very important for the performance of an application. When a program tries to allocate more memory on the Heap than that is freely available we encounter**out of memory errors**. An incorrectly managed heap could also cause a memory leak.

Go manages the heap memory by garbage collection. In simple terms, it frees the memory used by orphan objects, i.e, objects that are no longer referenced from the Stack directly or indirectly(via a reference in another object) to make space for new object creation.

As of version 1.12, the Golang uses a non-generational concurrent tri-color mark and sweep collector. The collection process roughly looks like the below, I don’t want to go into details as it changes from version to version. However, if you are interested in those, then I recommend[this](https://www.ardanlabs.com/blog/2018/12/garbage-collection-in-go-part1-semantics.html)great series.

The process starts when a certain percentage(GC Percentage) of heap allocations are done and the collector does different phases of work:

- **Mark Setup**(Stop the world): When GC starts, the collector turns on**[write barriers](https://www.memorymanagement.org/glossary/w.html#term-write-barrier)**so that data integrity can be maintained during the next concurrent phase. This step needs a very small pause as every running Goroutine is paused to enable this and then continues.
- **Marking**(Concurrent): Once write barriers are turned on the actual marking process is started in parallel to the application using 25% of the available CPU capacity. The corresponding`P`s are reserved until marking is complete. This is done using dedicated Goroutines. Here the GC marks values in the heap that is alive(referenced from the Stack of any active Goroutines). When collection takes longer the process may employ active Goroutine from application to assist in the marking process. this is called**Mark Assist**.
- **Mark Termination**(Stop the world): Once marking is done every active Goroutine is paused and write barriers are turned off and clean up tasks are started. The GC also calculates the next GC goal here. Once this is done the reserved`P`s are released back to the application.
- **Sweeping**(Concurrent): Once the collection is done and allocations are attempted, the sweeping process starts to reclaim memory from the heap that is not marked alive. The amount of memory swept is synchronous to the amount being allocated.

Let us see these in action for a single Goroutine. The number of objects is kept small for brevity. Click on the slides and move forward/backward using arrow keys to see the process:

&lt;a href="//speakerdeck.com/player/f162d0725e1940a69bdbb8c0cd9e302a"&gt;&lt;img alt="Speakerdeck" class="lozad" src="{{ site.baseurl }}/assets/images/placeholder.jpg" data-src="//speakerd.s3.amazonaws.com/presentations/f162d0725e1940a69bdbb8c0cd9e302a/slide_0.jpg"&gt;&lt;/a&gt;

*Note: If the slides look cut off at edges, then click on the title of the slide or[here](https://speakerdeck.com/deepu105/go-gc-visualized)to open it directly in SpeakerDeck.*

- We are looking at a single Goroutine, the actual process does this for all active Goroutines. The write barriers are turned on first.
- The marking process picks a GC root and colors it black and traverses pointers from it in a depth-first tree-like manner, it marks each object encountered grey
- When it reaches an object in a`noscan`span or when an object has no more pointers it finishes for the root and picks up the next GC root object
- Once all GC roots are scanned, it picks up a grey object and continues to traverse its pointers in a similar fashion
- If there are any pointer changes to an object when write barriers are on, the object gets colored grey so that GC re-scans it
- When there are no more grey objects left, the marking process is complete and the write barrier is turned off
- Sweeping will take place when allocations start

This has some stop-the-world process but it’s generally very fast that it is negligible most of the time. The coloring of objects takes place in the`gcmarkBits`attribute on the span.

---

# Conclusion

This post should give you an overview of the Go memory structure and memory management. This is not exhaustive, there are a lot more advanced concepts and the implementation details keep changing from version to version. But for most Go developers this level of information would be sufficient and I hope it helps you write better code, considering these in mind, for more performant applications, and keeping these in mind would help you to avoid the next memory leak issue you might encounter otherwise.

I hope you had fun learning this, stay tuned for the next post in the series.

---

# References

- [blog.learngoprogramming.com](https://blog.learngoprogramming.com/a-visual-guide-to-golang-memory-allocator-from-ground-up-e132258453ed)
- [www.ardanlabs.com](https://www.ardanlabs.com/blog/2018/12/garbage-collection-in-go-part1-semantics.html)
- [povilasv.me](https://povilasv.me/go-memory-management/)
- [medium.com/a-journey-with-go](https://medium.com/a-journey-with-go/go-memory-management-and-allocation-a7396d430f44)
- [medium.com/a-journey-with-go](https://medium.com/a-journey-with-go/go-how-does-the-garbage-collector-mark-the-memory-72cfc12c6976)
- [hub.packtpub.com](https://hub.packtpub.com/implementing-memory-management-with-golang-garbage-collector/)
- [making.pusher.com](https://making.pusher.com/golangs-real-time-gc-in-theory-and-practice/)
- [segment.com/blog](https://segment.com/blog/allocation-efficiency-in-high-performance-go-services/)
- [go101.org](https://go101.org/article/memory-block.html)

---

If you like this article, please leave a like or a comment.

You can follow me on[Twitter](https://twitter.com/deepu105)and[LinkedIn](https://www.linkedin.com/in/deepu05/).

Cover image inspired by[a-journey-with-go](https://medium.com/a-journey-with-go/go-discovery-of-the-trace-package-e5a821743c3c)

---

Post**4**of**6**in series**"Memory Management"**.

[« Prev post in series](/memory-management-in-v8/)[Next post in series »](/memory-management-in-rust/)

- [#computerscience](/tags#computerscience)
- [#garbagecollection](/tags#garbagecollection)
- [#go](/tags#go)
- [#programming](/tags#programming)

[« Polyglot inception with GraalVM. Why? Because it's fun 🏄](/polyglot-showdown-with-graalvm/)[Forget NodeJS! Build native TypeScript applications with Deno 🦖 »](/deno-runtime-for-typescript/)

---

Never miss a story from Technorage, follow me on[Mastodon](https://mastodon.social/@deepu105),[Linkedin](https://www.linkedin.com/in/deepu05)or[Twitter](https://twitter.com/deepu105).
This site uses Google Analytics which places[few cookies](https://developers.google.com/analytics/devguides/collection/analyticsjs/cookie-usage#gtagjs_google_analytics_4_-_cookie_usage). By using the site, you agree to their use.

## Explore→

[languages (15)](/tags#languages)[programming (15)](/tags#programming)[java (13)](/tags#java)[javascript (13)](/tags#javascript)[rust (9)](/tags#rust)[beginners (8)](/tags#beginners)[concurrency (7)](/tags#concurrency)[go (7)](/tags#go)[linux (6)](/tags#linux)[kubernetes (5)](/tags#kubernetes)[microservices (5)](/tags#microservices)[typescript (5)](/tags#typescript)[computerscience (4)](/tags#computerscience)[development (4)](/tags#development)[fedora (4)](/tags#fedora)[functional (4)](/tags#functional)[thepragmaticprogrammer (4)](/tags#thepragmaticprogrammer)[async (3)](/tags#async)[jhipster (3)](/tags#jhipster)[azure (2)](/tags#azure)[career (2)](/tags#career)[codequality (2)](/tags#codequality)[deno (2)](/tags#deno)[devops (2)](/tags#devops)[discuss (2)](/tags#discuss)[docker (2)](/tags#docker)[garbagecollection (2)](/tags#garbagecollection)[gnome (2)](/tags#gnome)[golang (2)](/tags#golang)[kde (2)](/tags#kde)[node (2)](/tags#node)[nodejs (2)](/tags#nodejs)[openjdk (2)](/tags#openjdk)[passkeys (2)](/tags#passkeys)[react (2)](/tags#react)[showdev (2)](/tags#showdev)[terminal (2)](/tags#terminal)[terraform (2)](/tags#terraform)[webassembly (2)](/tags#webassembly)[webauthn (2)](/tags#webauthn)[webdev (2)](/tags#webdev)[architecture (1)](/tags#architecture)[aws (1)](/tags#aws)[bash (1)](/tags#bash)[blogging (1)](/tags#blogging)[books (1)](/tags#books)[clojure (1)](/tags#clojure)[codenewbie (1)](/tags#codenewbie)[desktop (1)](/tags#desktop)[developerexperience (1)](/tags#developerexperience)[devrel (1)](/tags#devrel)[devsecops (1)](/tags#devsecops)[distributedsystems (1)](/tags#distributedsystems)[engineering (1)](/tags#engineering)[gaming (1)](/tags#gaming)[ide (1)](/tags#ide)[interview (1)](/tags#interview)[istio (1)](/tags#istio)[jdk (1)](/tags#jdk)[Jekyll (1)](/tags#Jekyll)[js (1)](/tags#js)[jvm (1)](/tags#jvm)[kotlin (1)](/tags#kotlin)[loom (1)](/tags#loom)[macos (1)](/tags#macos)[mastodon (1)](/tags#mastodon)[medium (1)](/tags#medium)[memory-management (1)](/tags#memory-management)[motivation (1)](/tags#motivation)[multithreading (1)](/tags#multithreading)[ohmyzsh (1)](/tags#ohmyzsh)[opensource (1)](/tags#opensource)[patternmatching (1)](/tags#patternmatching)[polyglot (1)](/tags#polyglot)[pragmatic (1)](/tags#pragmatic)[python (1)](/tags#python)[ruby (1)](/tags#ruby)[scala (1)](/tags#scala)[security (1)](/tags#security)[social (1)](/tags#social)[spring (1)](/tags#spring)[svelte (1)](/tags#svelte)[tech (1)](/tags#tech)[ubuntu (1)](/tags#ubuntu)[v8 (1)](/tags#v8)[vr (1)](/tags#vr)[vscode (1)](/tags#vscode)[web (1)](/tags#web)[windows (1)](/tags#windows)[womenintech (1)](/tags#womenintech)[writing (1)](/tags#writing)[zsh (1)](/tags#zsh)
