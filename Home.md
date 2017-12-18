This project is forked from forked from vitotai/BrewManiacEsp8266. 

Background:
I started working on a making my own controller due to not liking how my kettle acted with the time on/off method that other people use in their code. I opted to use phase corrected firing to allow a more even power which helps make the boil more stable. I was also having response issues when using a single ATmega328p and a UI. I found this project when looking for ideas on how to replace the computer I was using for the UI. 

I’m also using a single 220V element in my pot and the SSR is switching one side of the power. So I added the option for using a contactor to kill the power to the SSR and pot. 

I’ll link to the avr code once I get it tested.

Safety Note:
The ESP contactor code is currently using GPIO0. Don’t program the ESP with AC present. The contactor might switch on during programing. 

The PCF8574 contactor code is currently untested. 

[https://en.wikipedia.org/wiki/Phase-fired_controllers](https://en.wikipedia.org/wiki/Phase-fired_controllers)