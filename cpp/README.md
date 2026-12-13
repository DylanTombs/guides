# 5 free resources to get cracked at C++

The five from the reel, what to do with each, and the order to do them in. [Web version](https://dylantombs.github.io/guides/cpp/).

![The C++ logo over code and an electron orbital, from kavan's Simulating Atoms in C++](img/hero.jpg)

## The links

1. [The Cherno's C++ series](https://www.youtube.com/playlist?list=PLlrATfBNZ98dudnM48yfGUldqGD0S4FFb): 115 videos
2. [Simulating Atoms in C++](https://www.youtube.com/watch?v=OSAOh4L41Wg): a project to rebuild
3. [MIT's Introduction to C++ (6.096)](https://ocw.mit.edu/courses/6-096-introduction-to-c-january-iap-2011/): lecture notes + problem sets
4. [Coding Minecraft in One Week](https://www.youtube.com/watch?v=Xq3isov6mZ8): a game in C++ and OpenGL
5. [learncpp.com](https://www.learncpp.com/): free course, a quiz every chapter

## 1. The Cherno's C++ series

Short videos, one topic each, explaining what happens underneath. Watch the early ones in order (how C++ works, how the compiler works, how the linker works), then use the rest as a lookup when a topic doesn't click. Type what he types.

## 2. Simulating Atoms in C++

kavan's 14-minute video goes from a 2D atom to the Bohr model to orbitals drawn as particle clouds. Code: [kavan010/Atoms](https://github.com/kavan010/Atoms). [Web version](https://www.kavang.com/atom). Rebuild a small version: a window and one dot, then a 2D atom with orbiting electrons, then the orbital cloud by sampling random points with `<random>`.

## 3. MIT's Introduction to C++ (6.096)

January 2011, ten lecture-note PDFs (introduction, flow of control, functions, arrays and strings, pointers, classes, OOP, memory management, two on advanced topics) and four problem sets: set 1 for lectures 1-2, set 2 for 3-5, set 3 for 6-8, set 4 for 9-10, solutions for all four, plus a final project. No videos. Older C++, so use learncpp for `auto` and smart pointers.

## 4. Coding Minecraft in One Week

Hopson's 18-minute video builds a voxel game in C++ and OpenGL in seven days. Code: [Hopson97/MineCraft-One-Week-Challenge](https://github.com/Hopson97/MineCraft-One-Week-Challenge), with commits for the end of day one and day three. Your version, in order: one cube you can fly around, a 16×16 chunk drawing only visible faces, noise terrain, then extras.

## 5. learncpp.com

The free text course r/cpp_questions sends everyone to: from "what is a program" to classes, inheritance, virtual functions, templates and exceptions, in modern C++. Almost every chapter ends with a summary and a quiz with hidden solutions. Answer first, then compare. Set up your compiler and IDE in chapter 0 properly.

## The order I'd do it in

- **Weeks 1-4:** learncpp, a chapter or two a week, quiz every time; The Cherno for anything that doesn't click.
- **Alongside:** MIT's problem sets once you've done the matching topics.
- **After classes:** the Minecraft-style project, steps 1-2.
- **After pointers and memory:** the atom simulation.

## What I'd skip

- Fighting build tools on day one: use an IDE, learn CMake later.
- Watching all 115 Cherno videos before writing anything.
- Cloning a project and calling it yours.

## Extras

- The hook's book: **A Tour of C++** (3rd edition), Bjarne Stroustrup. Short, modern, not free.
- [cppreference.com](https://en.cppreference.com/) for the exact rules.
