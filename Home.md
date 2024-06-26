Welcome to the RTC-CLOCK- wiki!
<html>
<body>
<!--StartFragment--><h1>OLED Clock with DS1307 RTC</h1><p>This project uses an SSD1306 OLED display and a DS1307 Real-Time Clock (RTC) module to display the current date and time. The date and time can be updated via serial input.</p><h3>Components Required</h3><ol><li>MICROCONTROLLER board (e.g., Arduino Uno , Esp8266, esp32)</li><li>DS1307 RTC module</li><li>SSD1306 OLED display</li><li>Breadboard and connecting wires</li></ol><h3>Libraries Used</h3><ul><li><code>Wire.h</code></li><li><code>RTClib.h</code></li><li><code>Adafruit_GFX.h</code></li><li><code>Adafruit_SSD1306.h</code></li></ul><h3>Circuit Diagram</h3><p>Refer to the Connection Guide below for detailed connections.</p><h3>Setup and Installation</h3><ol><li><p><strong>Install Libraries</strong>:</p><ul><li>Open the Arduino IDE.</li><li>Go to <code>Sketch</code> -&gt; <code>Include Library</code> -&gt; <code>Manage Libraries</code>.</li><li>Search for and install the following libraries:<ul><li><code>RTClib</code></li><li><code>Adafruit GFX Library</code></li><li><code>Adafruit SSD1306</code></li></ul></li></ul></li><li><p><strong>Upload Code</strong>:</p><ul><li>Connect your Arduino board to your computer.</li><li>Open the provided Arduino sketch.</li><li>Select the appropriate board and port from the <code>Tools</code> menu.</li><li>Click on the upload button.</li></ul></li><li><p><strong>Setting the Time</strong>:</p><ul><li>Open the Serial Monitor (set baud rate to 115200).</li><li>Enter the time in the format <code>YYYY MM DD HH MM SS</code> to set the RTC.</li></ul></li></ol><h3>How It Works</h3><ul><li>The RTC module keeps track of the current date and time.</li><li>The OLED display shows the current day, date, month, year, and time.</li><li>The time is displayed in 12-hour format with AM/PM indication.</li></ul><h3>Functions</h3><ul><li><code>setup()</code>: Initializes the display and RTC module.</li><li><code>loop()</code>: Continuously updates the display with the current date and time.</li><li><code>displayTimeDate()</code>: Calculates and displays the current date and time on the OLED.</li><li><code>setTimeFromSerial()</code>: Reads and sets the time from the serial input.</li></ul><h3>Example Output</h3><pre><div class="dark bg-gray-950 rounded-md border-[0.5px] border-token-border-medium"><div class="flex items-center relative text-token-text-secondary bg-token-main-surface-secondary px-4 py-2 text-xs font-sans justify-between rounded-t-md"><span>makefile</span><div class="flex items-center"><span class="" data-state="closed"><button class="flex gap-1 items-center"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" viewBox="0 0 24 24" class="icon-sm"><path fill="currentColor" fill-rule="evenodd" d="M7 5a3 3 0 0 1 3-3h9a3 3 0 0 1 3 3v9a3 3 0 0 1-3 3h-2v2a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3v-9a3 3 0 0 1 3-3h2zm2 2h5a3 3 0 0 1 3 3v5h2a1 1 0 0 0 1-1V5a1 1 0 0 0-1-1h-9a1 1 0 0 0-1 1zM5 9a1 1 0 0 0-1 1v9a1 1 0 0 0 1 1h9a1 1 0 0 0 1-1v-9a1 1 0 0 0-1-1z" clip-rule="evenodd"></path></svg>Copy code</button></span></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="!whitespace-pre hljs language-makefile">MON 28
Jun 2023
<span class="hljs-section">11:59:59 AM</span>
</code></div></div></pre><h3>Troubleshooting</h3><ul><li>If the display doesn't turn on, check the connections and the I2C address.</li><li>Ensure the RTC module is properly connected and the battery is installed.</li></ul><hr><h2>Connection Guide</h2><h3>Connecting the Components</h3><h4>1. SSD1306 OLED Display</h4>
OLED Pin AND RTC Pin
-- | --
VCC | 5V
GND | GND
SCL | A5 [arduino] gpio105[esp8277] gpio22[esp32]
SDA | A4 [arduino] gpio104[esp8277] gpio21[esp32]

<h3>Circuit Diagram</h3>
Connect the components as shown below:


lua
Copy code
           +-----------+                  +-----------+
           |  OLED     |                  |  RTC      |
           |           |                  |           |
           |  VCC ---- 5V                 |  VCC ---- 5V
           |  GND ---- GND                |  GND ---- GND
           |  SCL ---- A5 (SCL)           |  SCL ---- A5 (SCL)
           |  SDA ---- A4 (SDA)           |  SDA ---- A4 (SDA)
           +-----------+                  +-----------+
Ensure all connections are secure. If using a breadboard, connect the VCC and GND lines to the power rails for easier wiring.

Final Setup
After connecting all components, upload the provided code to the Arduino. Open the Serial Monitor to set the initial time, and the current time and date should display on the OLED screen.

<!--EndFragment-->
</body>
</html>




