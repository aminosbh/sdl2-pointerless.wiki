# How to setup SDL2 with Code::Blocks on Windows

## Install Code::Blocks

The easiest way to setup Code::Blocks is to use the setup executable with MinGW (C/C++ compiler).  
Follow this tutorial: [Installing Code::Blocks](https://overiq.com/c-programming-101/installing-code-blocks)

## Setup SDL2

1. Download the development library from [www.libsdl.org](https://www.libsdl.org/download-2.0.php).

2. Use [WinRAR](https://www.win-rar.com/start.html) to extract the compressed file. Right-click on the downloaded file and click on `Extract file...`.

3. In the "Destination path" text field, set `C:\` as shown below, then click on `OK`.

4. Go to the `C:\` disk folder and verify that the SDL2 library was extracted successfully (as show below).

## Your first SDL2 project

1. Open Code::Blocks.
2. Click on `New` button (has a paper with a plus sign as icon).
3. Click on `Project...` as shown below.
4. In the opened window, scroll down and select `SDL2 project`, then click on `Go`.
5. The following window shows a welcome message, so it is better to tick the `Skip this page next time`, then click on `Next`.
6. Now you should give a title to your project (It is a good practice to don't use `spaces`)  
   Do not forget to select a folder to put your project in. Do that by clicking on the `...` button.  
   Then just click on `Next`.
7. At this step, you should select the location of the SDL2 library.  
   Click on `...` button.  
   Go to the `C:\<The library folder>\x86_64-w64-mingw32` as shown below.  
   In our case: `C:\SDL2-2.0.16\x86_64-w64-mingw32`  
   Then click on `Next`.
8. Click on `Finish` to create your project.
9. In the project tree (left panel), double-click on `main.cpp` to open it.
10. Remove all the content of the default `main.cpp` file. (Use `Ctrl + a` to select all)
11. Go to [sdl2-pointerless](https://raw.githubusercontent.com/aminosbh/sdl2-pointerless/master/src/main.c) and copy all the content to your `main.cpp` file. (Use `Ctrl + a` to select all)
12. Finally, build and run your project.








