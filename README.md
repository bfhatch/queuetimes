# queuetimes
# Theme Park ride queue times
# This is a circuit python program that connects a Raspberry Pi Pico W to the interenet to queue-times and pulls the .json file down and displays the ride ques for Disneyland, California Adventure, Universal Hollywood, Universal Orlando, Islands of Adventure, Epic Universe. 

# Hardware: 
            Raspberry Pi Pico
            .96" SSD1306 OLED display
            Miniature Micro momentary Tactile Push Button Switch
# How it works-
  Inside the Settings.toml file you can place your WiFi SSID and password. Once Connected it will connect to your network and pull the .json que wait times. The first park display is Disneyland, then by pressing the button you will cycle to the next park. All Parks are labled at the top of the screen with ride names, if too long for the display it will scroll the name. Below the ride name is the wait time in minutes. The Pico should disconnect from wifi, display everything then in 15 minsutes it connect again and pull and updated list. 
