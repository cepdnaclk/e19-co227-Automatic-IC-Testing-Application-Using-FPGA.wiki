## Solution Architecture

1. There is a Zero Insertion Force (ZIF) Socket to configure the IC.
1. The FPGA takes the IC number as the User Input through its IR Sensor Module.
1. Then, fetch the related data belonging to that particular IC. That data includes testing patterns, pin configurations, and all required other data.
1. Then the FPGA tests the IC with the testing pattern and compares the expected output.
1. Finally, display the result and if there is an error indicate the gate that has an error in the LCD board of the FPGA.

## Design Structure of the Testing System

![IC Tester Design Structure](https://github.com/cepdnaclk/e19-co227-Automatic-IC-Testing-Application-Using-FPGA/assets/78247019/5419e397-d831-40bb-a5a2-6d574031d537)


The design of this tester supports 14-pin DIP basic digital logic ICs from the 74 series TTL and CMOS family. The devices tested in this project are 74LS32, 74LS00, 74LS02, 74LS08, 74LS86 and 74LS386. The testing model used will be based on the functional fault.

![IC Tester Logical Testing Unit](https://github.com/cepdnaclk/e19-co227-Automatic-IC-Testing-Application-Using-FPGA/assets/78247019/31a4bdf2-bf59-4227-a770-b6412a20dc13)
