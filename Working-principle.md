# **Overview**
The cooling system is used at test beam measurements to cool down the DUT. The system uses two nitrogen lines. One line is used to supply the cold nitrogen into the cooling box which contains the DUT. It goes through a cooling reservoir which is filled with dry ice while the cold nitrogen is regulated by an electrical valve. 
The other nitrogen line supplies warm nitrogen and is controlled by a manual valve. This line is only used in the end to heat the box up safely. 

The temperature and humidity of the cooling box and the temperature of the cooling reservoir is measured and processed by an Arduino. The data is then send to the PC where a python program generates a control signal from it. This control signal is send to the electrical valve which regulates the nitrogen flow.

The current temperature and humidity in the DUT box as well as the temperature of the dry ice supply is monitored, logged to a file and published via a socket to view it using the [online_monitor](https://github.com/SiLab-Bonn/online_monitor) package. 

![PNG-Bild 25(1)](https://user-images.githubusercontent.com/116551792/214572883-500c9de2-159c-4d02-8244-05d3cb09b4d9.png)



# **Setup**
# **Starting the setup**
# **Further advices**


