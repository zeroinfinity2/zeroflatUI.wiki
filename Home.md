# Welcome to the zeroflatUI wiki!
## Setting up Weather 
The weather and location APIs should function automatically. 
1. First, a rough location is pulled from the IP address. 
2. Then, weather is pulled for that location. 
3. Weather is updated every hour.
<br/>

## What if I use a VPN?
Navigate to _@Resources/includes/weathersettings.inc_ inside the skin's directory. Open it with a text editor.
<p>Find the IPAddress variable. Delete the quotes, and put your IP address in:</p>

`IPAddress=127.0.0.1`

<p>Save the file, and reload the skin.</p>
<br/>

## I want to change my temperature units / windspeed units
Navigate to _@Resources/includes/weathersettings.inc_ inside the skin's directory. Open it with a text editor.
<p>Find the TempScale and TempSymbol variables:</p>

### For Celsius:
`TempScale=celsius` <br/>
`TempSymbol=˚C`

<p>Save the file. Make sure you save it as weathersettings.inc and encoding is UTF-16 LE. You will run into display issues with the incorrect encoding.</p>

### For Fahrenheit (default):
`TempScale=fahrenheit` <br/>
`TempSymbol=˚F`

<p>Save the file. Make sure you save it as weathersettings.inc and encoding is UTF-16 LE. You will run into display issues with the incorrect encoding.</p>
<br />

### Changing windspeed units
Change the following variable to your desired unit. It is case sensitive. <br />

`WindSpeedUnit=mph`

Accepted units:
* Miles per Hour (default) = `WindSpeedUnit=mph`
* Kilometers per Hour = `WindSpeedUnit=kph`
* Meters per second = `WindSpeedUnit=ms`
* Knots = `WindSpeedUnit=kn`



***
## Setting Up PiHole Monitor


