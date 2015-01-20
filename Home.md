Welcome to the CC-Turbine-Display wiki!

You will need ComputerCraft 1.65 by Dan200, Big Reactors by ErogenousBeef, and the other necessary things to make these work. (MC, Forge, etc). Open Peripherals(Core, Integration, Addons) may also be needed (I have not tested without)

Big Reactors: Working Turbine Setup with a Computer Port

ComputerCraft: Advanced Computer, 2 Advanced Monitors in Landscape and 2-3 Wired Modems and however much network cable you need.

Sample Setup:
![Sample Setup](http://i.imgur.com/ETW0EuR.png)

Shows Turbine Rotor RPM, Coils Engaged or Disengaged, and the amount of RF generated in real time.

This program is designed to spin up the turbine with the coils disengaged, to the "turbineHigh" number (1840 RPM Default) and then the coils will engage, and the turbine will be allowed to run as normal until/if the speed of the rotor falls below the "turbineLow" number (Default 1800). These numbers can be edited before being run to whatever you want. You want to run your turbine between 14,250 and 14,500 RPM? Be my guest. Just set those numbers before running the program. 

