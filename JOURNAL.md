---
title: "keyboard1"
github: "https://github.com/kkjesko/keyboard1"
description: "Custom-made keyboard designed to enhance programming and gaming"
created_at: "2026-12-21"
---

# December 21st 2026: <Initial Design Planning>

Made a 3D design of a keyboard using Blender, started constructing layout for keyboard in KiCAD, learned how keyboard matrixes function and work

![alt text](image.png)![alt text](image-1.png)![alt text](image-2.png)

**Total time spent: 1 hr 4 min**



# December 21st 2026: <Initial Design Planning>

Learned how KiCAD works and edited keyboard layout in KiCAD

![alt text](image-3.png)

**Total time spent: 1 hr 1 min**



# December 22nd 2026: <Initial Design Planning>

Edited keyboard layout in KiCAD, adjusted layout for bigger keys and fixed columns

![alt text](image-4.png)

**Total time spent: 59 min**



# December 22nd 2026: <Initial Design Planning>

Edited keyboard layout in KiCAD, realized that I needed more pins so added an MCP, and also went onto Slack for help about requirements for extra parts

![alt text](image-5.png)

**Total time spent: 45 min**



# December 23rd 2026: <Initial Design Planning in KiCAD>

Edited some more parts in my keyboard layout in KiCAD, replaced the old MCP with an MCP23S17, connected that MCP to the Raspberry Pi Pico, then connect the rows and columns to the Raspberry Pi Pico and MCP 23S17. After that, I used the ERC to check for errors and warnings. I had some errors within my buttons on my keyboard, some wiring between the rows and Raspberry Pi Pico, and the capacitor connecting VDD to VSS of the MCP 23S17. I fixed all of them and have no more errors, but still have some warnings. I also added an extra row to the top of my keyboard because I miscounted my rows.

![alt text](image-6.png)![alt text](image-7.png)![alt text](image-8.png)

**Total time spent: 59 min**



# December 24th 2026: <Initial Design Planning in KiCAD>

Edited some more parts in my keyboard layout in KiCAD, removed unnecessary junctions, and got rid of all wires connecting rows and colummns to the Raspberry Pi Pico and MCP. Also added 0.91 inch OLED screen and Rotary Encoder Switch and connected both to Raspberry Pi Pico, and to do that I moved some columns on the right side of the Rasperry Pi Pico to the right side of the MCP. Lastly, learned and looked into how to setup RGB layout for keyboard, but did not create it yet, and ran ERC to check for any errors and warnings, and received none.

![alt text](image-9.png)![alt text](image-10.png)![alt text](image-11.png)

**Total time spent: 2 hrs 6 min**