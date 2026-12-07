# SNES Peripheral BIOS Sources
This repository contains the source code to the BIOS programs for communicating with the SNES Mouse, Multiplayer 5 (Multi5), and Super Scope.  
The sources for the Mouse and Multi5 were transcribed from Book II of the Super NES Development Manual. Source code for the mouse BIOS [already exists otherwise](https://snescentral.com/article.php?id=1240), but the copy included here is formatted similarly to how it is presented in the manual.  
  
The source for the Scope was reconstructed based on the Scope BIOS present in Yoshi's Safari, as the Scope BIOS is mysteriously absent from the Super NES Development Manual.  
Interestingly, Yoshi's Safari is the only Super Scope game to use an official Nintendo BIOS program. All other Super Scope games use their own custom routines.  
The formatting of and comments in the reconstructed source were based loosely on the formatting and style of the Multi5 sources.  
  
# Notes
The mouse BIOS has a typo in the `speed_change` routine where `lda mouse_con,x` should be `lda mouse_con0,x`. When assembled as-is, `speed_change` will read from a bogus location in memory (likely ROM as `mouse_con` is a stray label above the actual `mouse_con0` and `mouse_con1` variable declarations) and mouse detection will fail, causing `speed_change` to return early.
