## Power System Assembly (Vision/AI Module)

[[images/Slide25.PNG]]

The CAD model shows a breakdown of the electronics used in the Vision/AI module. The buck converter is used to step down the input voltage supplied by the battery and regulates the output voltage. The 5-port Ethernet Switch facilitates the communication between the Cerulean Omniscan 450 Side Scan Sonars, Jetson Orin NX, and the communication bridge between the Raspberry Pi 4 in separate module and the Orin NX via the Fathom Tether cable. The Orin NX is used for edge computing and processing the data from various sensors of the ROV to execute complex algorithms for navigation and vision-based applications. 

[[images/Slide18.PNG]]

Comparison between the CAD model and the physical prototype.

Each channel of the power terminal block is electrically separated, which serves as the connection points for input and output power channels for the electronics. The buck converter steps down the input voltage from the battery via the input power channel wiring connection to an output voltage of 18 V and then connected to the output power channel, to power the electronics. The Orin NX requires an input voltage of 5 to 20V, and the side scan sonar power modules require an input voltage of 10 to 30V. 
