## Install Code::Blocks

The easiest way to setup Code::Blocks is to use the setup executable with MinGW (C/C++ compiler).  
Follow this tutorial: [Installing Code::Blocks](https://overiq.com/c-programming-101/installing-code-blocks)


## Setup SDL2

1. Download the development library from [www.libsdl.org](https://www.libsdl.org/download-2.0.php).

![Download SDL2 dev lib](images/01-download-sdl2.png)

2. Use [WinRAR](https://www.win-rar.com/start.html) to extract the compressed file. Right-click on the downloaded file and click on `Extract file...`.

![SDL2 archive contextmenu](images/02-sdl2-contextmenu.png)

3. In the "Destination path" text field, set `C:\` as shown below, then click on `OK`.

![Extract SDL2](images/03-extract-sdl2.png)

4. Go to the `C:\` disk folder and verify that the SDL2 library was extracted successfully (as show below).

![Verify SDL2](images/04-verify-sdl2-extracted.png)


## Your first SDL2 project

1. Open Code::Blocks.
2. Click on `New` button (has a paper with a plus sign as icon).
3. Click on `Project...` as shown below.

![](images/05-create-sdl2-project-01.png)

4. In the opened window, scroll down and select `SDL2 project`, then click on `Go`.

![](images/05-create-sdl2-project-02.png)

5. The following window shows a welcome message, so it is better to tick the `Skip this page next time`, then click on `Next`.

![](images/05-create-sdl2-project-03.png)

6. Now you should give a title to your project (It is a good practice to don't use `spaces`)  
   Do not forget to select a folder to put your project in. Do that by clicking on the `...` button.  
   Then just click on `Next`.

![](images/05-create-sdl2-project-04.png)

7. At this step, you should select the location of the SDL2 library.  
   Click on `...` button.  

![](images/05-create-sdl2-project-05.png)

Go to the `C:\<The library folder>\x86_64-w64-mingw32` as shown below.  
In our case: `C:\SDL2-2.0.16\x86_64-w64-mingw32`  

![](images/05-create-sdl2-project-06.png)

Then click on `Next`.

![](images/05-create-sdl2-project-07.png)

8. Click on `Finish` to create your project.

![](images/05-create-sdl2-project-08.png)

9. In the project tree (left panel), double-click on `main.cpp` to open it.

![](images/05-create-sdl2-project-09.png)

10. Remove all the content of the default `main.cpp` file. (Use `Ctrl + a` to select all)
11. Go to [sdl2-pointerless](https://raw.githubusercontent.com/aminosbh/sdl2-pointerless/master/src/main.c) and copy all the content to your `main.cpp` file. (Use `Ctrl + a` to select all)

![](images/05-create-sdl2-project-10.png)

12. Finally, build and run your project.

![](images/05-create-sdl2-project-11.png)


## Getting started with SDL2

Take a look on the [SDL2 pointerless project](https://github.com/aminosbh/sdl2-pointerless#getting-started).  
It is one-file C SDL2 project. It is meant for beginners to let them create SDL-based projects without any pointer specific knowledge. It offers a micro-library that help create any grid-based user interface.  
The only dependency of this project is the SDL2 library.


## SDL2 examples, projects and tutorials

See [SDL/SDL2 samples and projects](https://github.com/aminosbh/sdl-samples-and-projects)


## License

Author: Amine B. Hassouna [@aminosbh](https://github.com/aminosbh)

This tutorial is distributed under the terms of the MIT license
