## Application

This IoT code implements a simple application that retrieves data from an API and displays it on an ILI9341 TFT display. The code is written in Arduino and utilizes several libraries such as WiFi, HTTPClient, ArduinoJson, Adafruit_GFX, and Adafruit_ILI9341.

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

## Demo

This code demonstrates a basic IoT application where data is fetched from an API and displayed on a TFT display, allowing users to interact with the system by pressing a button to request the next location.

[App Demo](https://wokwi.com/projects/366319509313297409)