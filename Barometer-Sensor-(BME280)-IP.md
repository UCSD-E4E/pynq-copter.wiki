# Overview
One of the parameters we keep track of to control the hexacopter is altitude, which is important in determining thrust compensation needed based on given remote control (RC) settings. There are a variety of sensors that can be used to acquire data and calculate altitude. For the hexacopter design, the barometer sensor we used for altitude calculations is the BME 280. This sensor takes humidity, pressure, and temperature data, and uses the I2C communication protocol to read and write these data measurements to its master module that we developed on a PYNQ-Z1 board platform, in this case, the BME 280 HLS IP Core. The IP Core in turn uses the acquired data to calculate altitude.

# Interface
The barometer sensor IP core, BME 280 HLS (bmeDriver), interfaces with the existing Vivado library IIC IP core as a “Master AXI” (m_axi) core, to receive pressure data from the Barometer Sensor as follows:
Registers on the IIC IP Core are accessed using Address Mapping and Offsets, as shown below:

For a more detailed conceptual explanation of data transfer on the IIC Bus using the Vivado IIC IP Core, refer to Chapter 3 on page 29 on the AXI IIC Bus Interface V2.0 Datasheet, dated October 5, 2016.
The BME 280 HLS IP core takes unsigned 32-bit integer readings from the barometer sensor and outputs the pressure difference values as a signed 32-bit integer to the Normalizer IP Core.

# BME 280 HLS IP Core Operation
The following steps outline the communication process between the BME 280 HLS IP Core and the Vivado IIC IP core to collect readings from the barometer sensor and perform calculations:
* Initialize the Vivado IIC IP Core to read and write data by following initialization steps as specified in the “Dynamic Controller Logic Flow – Pseudo Code for Dynamic IIC Accesses” section of the Vivado IIC IP Core datasheet (AXI IIC Bus Interface V2.0 Datasheet, page 36). Fig. 1 (shown above) demonstrates these initialization steps.

* Since pressure data is a direct correlation of altitude, and raw temperature data is used to calibrate raw pressure data, we initialize the BME280 configuration registers as specified in the BME280 datasheet to (sample/read) only raw pressure and temperature values. We configured the barometer sensor using the recommended Gaming Mode of Operation settings since it to provide the fastest possible data output rate at 83 Hz.
```
//////////////////BME280 SET UP////////////////
//WRITE TO RESET REGISTER ON BAROMETER SENSOR
iic[IIC_INDEX+IIC_TX_FIFO_OFF] = 0x1EC;
iic[IIC_INDEX+IIC_TX_FIFO_OFF] = 0xE0;
iic[IIC_INDEX+IIC_TX_FIFO_OFF] = 0xB6; 
//SKIP HUMIDITY MEASUREMENTS 
iic[IIC_INDEX+IIC_TX_FIFO_OFF] = 0x1EC;
iic[IIC_INDEX+IIC_TX_FIFO_OFF] = 0xF2;
iic[IIC_INDEX+IIC_TX_FIFO_OFF] = 0x00; 

//GAME CONTROL SETTINGS --> 83 Hz
//ENABLE PRESSURE MEASUREMENT, SKIP TEMPERATURE
iic[IIC_INDEX+IIC_TX_FIFO_OFF] = 0x1EC;
iic[IIC_INDEX+IIC_TX_FIFO_OFF] = 0xF4; 
iic[IIC_INDEX+IIC_TX_FIFO_OFF] = 0x2F; //pressure x4, temperature x1;  

//CONFIGURE REGISTER SETTINGS: time sampling, time constant IIR Filter
iic[IIC_INDEX+IIC_TX_FIFO_OFF] = 0x1EC;
iic[IIC_INDEX+IIC_TX_FIFO_OFF] = 0xF5; 
iic[IIC_INDEX+IIC_TX_FIFO_OFF] = 0x10; //time standby 0.5 ms 
```

* To accomplish multiple register reads in one cycle, also known as “burst” reads, on the BME 280 sensor using the Vivado IIC Bus IP Core, the Pseudo Code for Dynamic IIC Accesses to Read Four Bytes from an IIC Slave sequence example was used. The following is a step by step guide on how this sequence was applied to get raw temperature and pressure data:
    1. Write the barometer sensor address (0x76) to the TX_FIFO register (0x108) on the IIC bus with a START bit (0x1) at the beginning and WRITE access (0xEC).
    ```
    //SET STOP BIT AND NUMBER OF BYTES TO READ
    iic[IIC_INDEX+IIC_TX_FIFO_OFF] = 0x1EC;
    ```
    2. Since the I2C communication protocol is used, to write the BME280 sensor address with a START bit and WRITE access, you will need to convert BME280 sensor address (0x76) to its binary form, apply a single shift left operation, and convert back to hexadecimal (0xEC). Write the address of the data register you want to begin reading 6 bytes from to the TX_FIFO.
    ```
    //SET STOP BIT AND NUMBER OF BYTES TO READ
    iic[IIC_INDEX+IIC_TX_FIFO_OFF] = 0xF7;
    ```
    3. write the BME 280 sensor address with a START bit and READ access to the TX_FIFO.
    ```
    //Write SENSOR ADDRESS TO TX_FIFO READ ACCESS
    iic[IIC_INXED+IIC_TX_FIFO_OFF] = 0x1ED;
    ```
    4. To write the sensor address with a START bit and READ access, convert the sensor address (0x76) to its binary form, shift left once, add the result by 1, and convert the final result to hexadecimal (0x1ED). To specify number of bytes you want to read, or how many registers starting from the data register written to the TX_FIFO beforehand (in our case pressure_msb register 0xF7), write a STOP bit and the NUMBER OF BYTES you want to read. To do this properly, write the STOP BIT first in hex form (0x2) followed by hexadecimal 6 as follows 
    ```
    //SET STOP BIT AND NUMBER OF BYTES TO READ
    iic[IIC_INDEX+IIC_TX_FIFO_OFF] = 0x206;
    ```

* To store the 6 bytes of complete temperature and pressure data received by the IIC IP Core RX FIFO (after data transmission between IIC Core and barometer sensor is complete), first ensure the RX_FIFO is not empty by checking the value of bit 6 on the IIC IP Core Status Register of the IIC bus. Bit 6 keeps track of whether the Receive FIFO is empty. (Refer to pg. 19 on the AXI IIC Bus Interface V2.0 Datasheet)
    * This check is done by “AND”-ing the value read from the status register with hexadecimal 0x40. This operation allows tracking of bit 6 only.
    * While bit 6 on the IIC IP Core Status Register is “0”, the IIC IP Core RX FIFO is not empty, and we can store the 3 temperature bytes and 3 pressure bytes received by the IIC IP Core RX_FIFO into an array. Once all bytes are read and stored from the RX FIFO, IIC IP Core Status Register bit 6 goes HIGH and the RX FIFO will be empty.
* Once the values for temperature and pressure MSB, LSB, and XLSB registers are stored in an array, operations are performed using the respective three temperature and pressure bytes to produce single raw temperature and pressure values.
* To calibrate raw pressure values, first calibrate raw temperature values. These calibration equations can be found in the Adafruit BME280 library, referenced below.  
* Once an actual pressure value is determined, the barometer is zeroed upon power up by taking the first 10 pressure values received and averaging these values to set a basepoint.
* Once 10 initial pressure values are received and a basepoint is determined, the difference in pressure from ground (or basepoint) is sent to the Normalizer IP to calculate minimum and maximum possible pressure values, specified in the BME 280 datasheet.
# Additional Notes
Integrate barometer sensor IP core with IMU sensor IP core
Goal: Read and write to more than one sensor using a single Vivado IIC IP Core
Multibyte readings of trimming values instead of declaring and initializing all 9 in the IP core
# References
BME 280 Datasheet: https://ae-bst.resource.bosch.com/media/_tech/media/datasheets/BST-BME280_DS001-12.pdfhtt
Vivado AXI IIC Bus Interface IP Core Datasheet:
ps://japan.xilinx.com/support/documentation/ip_documentation/axi_iic/v2_0/pg090-axi-iic.pdf

***
Written by Indira Avendano  
Modified by Brennan Cain
