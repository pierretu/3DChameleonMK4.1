# 3DChameleon MK4.1 Revised by Audiophi

Original author and creator of this project: https://github.com/3DChameleon/3DChameleonMk4

I have made a new board for the 3D Chameleon with added labled outputs for Servo, Oled and various text label to the different parts outlined to make it easier for the user to assemble the connections to the board.
There is also an updated Gerber file made for the project under the folder production. Inside the same folder are the necessary files if you would like some PCB manufacturer to assemble the card for you.

Under the folder bom you will find an HTML file that visually show you where to place each component on the board.

There are also some minor change in the SelectorFirmwareMK4.1.ino:
- filamentPin have been added for specific use for the servo and the 3D Clippy
- Both drivers are powered down during the use of the servo

Software used to revise the original project was KiCad 9.0

![Preview of the front of the revised board](https://github.com/pierretu/3DChameleonMK4.1/blob/main/Project%20Files/3DChameleonMK4.1_revised_by_Audiophi-Front.png)
![Preview of the back of the revised board](https://github.com/pierretu/3DChameleonMK4.1/blob/main/Project%20Files/3DChameleonMK4.1_revised_by_Audiophi-Back.png)

---
Welcome to the 3DChameleon 4 Color Changer Source Respository

Please use this as a basis for your own multi color solution, whether that be commerical or private. The whole idea of the 3DChameleon is to bring color printing to everyone. Use this, learn from it, improve it, share it... make 3D printing beautiful!

This project is 100% open source using the MIT Open Source license. The original Tinkercad files are here: https://www.tinkercad.com/things/4nptaDc06M6-3dchameleon-40-current-version

Copyright 2024 William J. Steele

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the “Software”), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
