<!-- SECOURSES:START -->
<div align="center">

# SOLID Principles in C#: Examples and Interview Answers (.NET)

**All five SOLID design principles as C# code, each in a wrong and a corrected version, with a free 68-minute video tutorial and short interview answers.**

<a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="SECourses on Patreon"></a>
<a href="https://furkangozukara.com/videos/solid-principles-full-tutorial-in-c-interview-answers-design-patterns/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=034zM9MQdkU"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **Course materials by Dr. Furkan Gözükara.** The lectures are free to watch. More files, apps and direct support are on Patreon: **[SECourses on Patreon](https://www.patreon.com/c/SECourses)**
>
> Questions about using the materials? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).

SOLID stands for five rules that keep object oriented code easy to change. In this tutorial Dr. Furkan Gözükara writes a class that breaks each rule and then the version that follows it, so you can run both and compare.

The examples are simple on purpose: an invoice, a fruit, a printer and an employee record. They are a good preparation for a C# or .NET job interview.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=034zM9MQdkU"><img src="https://img.youtube.com/vi/034zM9MQdkU/maxresdefault.jpg" width="100%" alt="Solid Principles Full Tutorial In C# - Interview Answers - Design Patterns In .NET - Coding Examples"></a><br><a href="https://www.youtube.com/watch?v=034zM9MQdkU"><b>Solid Principles Full Tutorial In C# - Interview Answers - Design Patterns In .NET - Coding Examples</b></a><br><a href="https://furkangozukara.com/videos/solid-principles-full-tutorial-in-c-interview-answers-design-patterns/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=V26mbmrSUCk"><img src="https://img.youtube.com/vi/V26mbmrSUCk/maxresdefault.jpg" width="100%" alt="Coupling Explained: One Copied Rule Ties 3 Parts | Software Engineering Full Course, Lecture 5"></a><br><a href="https://www.youtube.com/watch?v=V26mbmrSUCk"><b>Coupling Explained: One Copied Rule Ties 3 Parts | Software Engineering Full Course, Lecture 5</b></a><br><a href="https://furkangozukara.com/videos/why-did-we-build-it-this-way-decision-records-software-engineering/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 🗂️ Five principles, wrong and right

| Principle | Breaks the rule | Follows the rule | Starts in the video at |
|---|---|---|---|
| **S** Single responsibility | [SingleResponsibilityViolation.cs](SingleResponsibilityViolation.cs) | [ProperInvoice.cs](ProperInvoice.cs), [Logger.cs](Logger.cs), [MailSender.cs](MailSender.cs) | 10:09 |
| **O** Open-closed | [BreaksOpenClosed.cs](BreaksOpenClosed.cs) | [ProperOpenClosed.cs](ProperOpenClosed.cs) | 21:18 |
| **L** Liskov substitution | [LiskovViolation.cs](LiskovViolation.cs) | [ProperLiskovPrinciple.cs](ProperLiskovPrinciple.cs) | 33:13 |
| **I** Interface segregation | [InterfaceViolation.cs](InterfaceViolation.cs) | [ProperInterfaceSegration.cs](ProperInterfaceSegration.cs) | 42:35 |
| **D** Dependency inversion | [DependencyInversionViolation.cs](DependencyInversionViolation.cs) | [ProperDependencyInversion.cs](ProperDependencyInversion.cs) | 54:30 |

## 🎯 Short answers for a job interview

- **Single responsibility:** a class has one reason to change. The invoice class stops sending mail and writing logs.
- **Open-closed:** add behavior with a new class instead of editing tested code. Each invoice type calculates its own discount.
- **Liskov substitution:** a child class can replace its parent without changing the result. An orange is a fruit, not a kind of apple.
- **Interface segregation:** small interfaces. A simple printer does not have to implement fax and duplex printing.
- **Dependency inversion:** business logic depends on an interface such as `IEmployeeDataAccess`, not on a concrete database class.

## ▶️ Run the examples

Open [solid design principles.sln](solid%20design%20principles.sln) in Visual Studio. The project targets .NET 7 with WPF. Set a breakpoint in [MainWindow.xaml.cs](MainWindow.xaml.cs) and step from the wrong version into the right one.

Lecture video of this repository: https://youtu.be/034zM9MQdkU on [SECourses](https://www.youtube.com/SECourses)

## 📚 Go deeper

- [Object oriented programming in C#](https://github.com/FurkanGozukara/CSE215-2020-object-oriented-programming-with-cSharp): classes, inheritance and interfaces from the start
- [Software Engineering 2026-2027](https://github.com/FurkanGozukara/Software-Engineering-Full-Lecture-2026-2027-Fall): lecture 5 on coupling uses the same way of thinking for a whole system

## 📖 Guides on furkangozukara.com

- [C# Programming (Expert/Master) Object Oriented (OOP) Full Course 👨‍💻 (FREE)](https://furkangozukara.com/playlists/c-programming-expert-master-object-oriented-oop-full-course-free/): A free expert-level C# object oriented programming (OOP) course, given as a university course.
- [C# .NET Core Programming: Tips - Guides - Best Practices - Tutorials](https://furkangozukara.com/playlists/c-net-core-programming-tips-guides-best-practices-tutorials/): Welcome to our C# .NET Core Programming playlist!
- [Software Engineering Full Course](https://furkangozukara.com/playlists/software-engineering-full-course/): This is a dedicated playlist for all lectures of the Software Engineering course that is given in a full semester education.
- [Software Engineering Full Course: Requirements, Design, Testing & Delivery (14 Lectures)](https://furkangozukara.com/playlists/software-engineering-full-course-requirements-design-testing-delivery/): Learn software engineering with this free 14-lecture full course: requirements, UML-style modeling, software architecture, Git and code review, testing.

## 🧩 Related SECourses apps and posts

- **[C# Async Await Synchronization: Multithreaded Programming in .NET Core](https://www.patreon.com/posts/77858916)**: C# source code that shows how to achieve synchronization in async await multithreaded programming on .NET Core, with an example project using SemaphoreSlim. ([guide](https://furkangozukara.com/apps/c-async-await-synchronization-multithreaded-programming-in-net-core/))
- **[WPF Tutorial: Event Bindings, TextBox Placeholder and Async Yield Return](https://www.patreon.com/posts/75711022)**: WPF lecture on synchronizing UI elements in a .NET Core 7 app with event bindings, a TextBox placeholder and async yield return, with source code attached. ([guide](https://furkangozukara.com/apps/wpf-tutorial-event-bindings-textbox-placeholder-and-async-yield-return/))

## ❓ Questions and answers

**What does SOLID stand for?**

Single responsibility, open-closed, Liskov substitution, interface segregation and dependency inversion.

**What is a simple example of the single responsibility principle in C#?**

An invoice class that also sends mail and writes logs has three jobs. `ProperInvoice.cs` moves mail and logging into their own classes.

**Is dependency inversion the same as dependency injection?**

No. Dependency inversion is the rule to depend on abstractions. Dependency injection is one way to do it, by passing the object in from outside.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

<!-- SECOURSES:END -->
