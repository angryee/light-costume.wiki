# Project Directory Structure

The project uses the following directory structure:

/ - The root of the project
/ExtRef/      - Datasheets for all electronic components are stored here.

[/Components/](https://github.com/angryee/light-costume/tree/master/Components)  - Design files for various components (eg a PCB, firmware, etc)

[/Components/uC_Board/](https://github.com/angryee/light-costume/tree/master/Components/uC_Board) - Design files for the PCB and electronics making up the main project board containing microcontroller, accelerometer, battery, etc.

[/Components/uC_Board/Schematic/streetlight.dsn](https://github.com/angryee/light-costume/blob/master/Components/uC_Board/Schematic/streetlight.dsn) - Schematic for the main board in TinyCAD 2.80.03 format.  The netlist for PCB layout is generated from this schematic.

[/Components/uC_Board/Layout/uc_booard.fpc](https://github.com/angryee/light-costume/blob/master/Components/uC_Board/Layout/uc_booard.fpc) - FreePCB v1.359-formatted layout project file for main board.  Gerbers are generated from this file.

[/Components/uC_Board/Layout/Netlist/streetlight.net](https://github.com/angryee/light-costume/blob/master/Components/uC_Board/Layout/Netlist/streetlight.net) - PADS-PCB-formatted netlist of project main board. Imported by FreePCB to help generate layout project file.

[/Components/uC_Board/Layout/CAM/](https://github.com/angryee/light-costume/blob/master/Components/uC_Board/Layout/CAM/) - Directory containing Gerber files for main board layout.  These files can be sent to a board house for manufacture.  They are generated from the layout project file.  The only layers utilized in this design are top copper and top silk.


         