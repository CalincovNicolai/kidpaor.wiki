## Application

This IoT code implements a simple application that retrieves data from an API and displays it on an ILI9341 TFT display. The code is written in Arduino and utilizes several libraries such as WiFi, HTTPClient, ArduinoJson, Adafruit_GFX, and Adafruit_ILI9341.

![image](https://github.com/CalincovNicolai/kidpaor/assets/77538373/e39f1d3e-58b9-4e48-98b5-b6d85f520930)

### Inputs

Button Input: A push button connected to pin 5 is used as an input to trigger the retrieval of data from the API.

### Outputs

TFT Display: An ILI9341 TFT display is used as the output device to show the retrieved data.

### Functionality

1. Connecting to Wi-Fi: The code connects to a Wi-Fi network using the provided SSID and password.
2. Display Initialization: The TFT display is initialized and configured, including the rotation and text color settings.
3. Retrieving Data from API: The getLocation() function makes an HTTP GET request to the specified API endpoint. It retrieves the response and parses it using the ArduinoJson library. The "location" value from the JSON response is extracted.
4. Displaying Data: The retrieved "location" value is displayed on the TFT display using the nextLocation() function. Before displaying the location, a loading message is shown briefly.
5. Button Input: The code continuously checks the state of the button connected to pin 5. When the button is pressed, the TFT display is cleared, and the nextLocation() function is called again to retrieve and display the next location.

### Technologies Used

* Arduino: The code is written in Arduino programming language, making use of the Arduino IDE or platform.
* WiFi Library: The WiFi library enables the connection to a Wi-Fi network.
* HTTPClient Library: The HTTPClient library is used to perform HTTP GET requests to the API endpoint and retrieve the response.
* ArduinoJson Library: The ArduinoJson library is utilized to parse the JSON response from the API and extract the desired data.
* Adafruit_GFX Library: The Adafruit_GFX library provides graphics functions used for TFT display interaction.
* Adafruit_ILI9341 Library: The Adafruit_ILI9341 library is specifically designed to drive the ILI9341 TFT display and provides the necessary functions for display initialization, text rendering, etc.

### How to Connect

To connect the hardware components for this IoT code, follow these steps:

1. ILI9341 TFT Display:

* Connect the VCC pin of the display to a 5V power source.
* Connect the GND pin of the display to the ground (GND) of your Arduino.
* Connect the TFT_CS pin of the display to pin 15 of your Arduino.
* Connect the TFT_DC pin of the display to pin 2 of your Arduino.
* Optionally, connect the TFT_RST pin of the display to a digital pin of your Arduino if you want to perform a reset.

2. Push Button:

* Connect one terminal of the push button to the ground (GND) of your Arduino.
* Connect the other terminal of the push button to pin 5 of your Arduino.
* Add a pull-up resistor between pin 5 and the 5V power source. This can be achieved by connecting a resistor (typically 10k ohms) between pin 5 and the 5V power source.

3. Wi-Fi Connectivity:

* Connect your Arduino board to a Wi-Fi module or an ESP8266/ESP32 board that supports Wi-Fi connectivity.
* Depending on the board/module you are using, follow the appropriate connections for establishing a Wi-Fi connection. This typically involves connecting the required pins (e.g., RX, TX) for serial communication with the Wi-Fi module.

4. Serial Communication:

* Connect the RX pin of your Arduino to the TX pin of the Wi-Fi module.
* Connect the TX pin of your Arduino to the RX pin of the Wi-Fi module.
* Make sure to power your Arduino board separately with a suitable power source (e.g., USB connection or external power supply).

Once you have connected the hardware components as described above, you can upload the code to your Arduino board and run the IoT application. The code will establish a Wi-Fi connection, retrieve data from the specified API endpoint, and display it on the ILI9341 TFT display. Pressing the push button will trigger the next location to be fetched and displayed on the TFT display.

## Demo

This code demonstrates a basic IoT application where data is fetched from an API and displayed on a TFT display, allowing users to interact with the system by pressing a button to request the next location.

[App Demo](https://wokwi.com/projects/366319509313297409)