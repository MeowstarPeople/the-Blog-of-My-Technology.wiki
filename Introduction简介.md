**# Goals目标**

We want to facilitate the writing and the maintenance of Android applications.

我们的目标就是使得Android应用的编写和维护更加容易。

We believe that simple code with clear intents is the best way to achieve those goals.

我们坚信，简洁的代码加上清晰的意图，是达成这些目标的最好方法。

Robert C. Martin wrote:

Robert C. Martin这样写道：

The ratio of time spent reading [code] versus writing is well over 10 to 1 [therefore] making it easy to read makes it easier to write.
阅读代码的时间和写代码的时间比率超过10:1，因此易读的代码使得写更简单。
While we all enjoy developing Android applications, we often wonder: Why do we always need to write the same code over and over? Why are our apps harder and harder to maintain? Contextand Activity god objects, complexity of juggling with threads, hard to discover API, loads ofanonymous listener classes, tons of unneeded casts... can't we improve that?

当我们享受开发Android程序时，经常会想到：为什么我们总是重复地写着相同的代码？为什么我们的app越来越难以维护？ Context和 Activity 是神奇的对象，特别是和threads混杂在一起后将会更加复杂，很难去暴露API，大量的匿名监听类和不必要的强制转换……我们不能改进这些状况吗？

How?如何改进？

Using Java annotations, developers can show their intent and let AndroidAnnotations generate the plumbing code at compile time.

使用Java注解，开发者可以指示他们的意图，并让Androidannotations在编译时生成样板代码。

