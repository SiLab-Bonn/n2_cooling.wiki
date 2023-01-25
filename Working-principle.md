The setup's goal is to cool down nitrogen gas (dry air) using a supply of dry ice which is then fed to a styrofoam box containing the device under test (DUT).
To control the temperature, the cooled nitrogen gas gets mixed with nitrogen gas at room temperature to stabilize the temperature in the DUT box (blue lines). A temperature sensor in the DUT box works as input to a feedback loop that controls the mixture of cold and hot nitrogen gas by means of an electrical flowmeter to achieve stable operating conditions for the DUT.

![PNG-Bild 23](https://user-images.githubusercontent.com/116551792/214572809-c13df2f6-b838-417a-bacc-054b30c8b29c.png)


The current temperature and humidity in the DUT box as well as the temperature of the dry ice supply is monitored, logged to a file and published via a socket to view it using the [online_monitor](https://github.com/SiLab-Bonn/online_monitor) package.