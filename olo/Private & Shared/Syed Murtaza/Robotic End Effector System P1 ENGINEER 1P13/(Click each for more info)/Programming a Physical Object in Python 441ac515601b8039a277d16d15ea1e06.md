# Programming a Physical Object in Python

Category: Design Skils

I primarily outlined a modular Q-arm motion program, with functions for reaching for and picking up individual objects and moving them to the basket. Separating repeated tasks made individual motions easier to adjust when overheating, motor imprecision or unexpected power-offs disrupted testing.

I also connected to the Q-arm via VNC, uploaded the folder containing the linked Python files, and ran the main file to execute the program on the arm. I combined the team’s Python files in a single folder and used `import` to link the relevant files to the main program