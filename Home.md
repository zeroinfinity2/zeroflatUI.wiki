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
zero FlatUI has the ability to monitor your PiHole, measuring total queries, percentage of queries blocked, daily ads blocked, recent ads blocked, and the top 5 blocked urls, organized in a tasteful circular chart. It also monitors the protection status of your PiHole, and allows you to enable or disable PiHole protection by clicking the green or red text. 

To enable basic functionality, all you'll need is the IP address of your PiHole. To enable full functionality, you'll need access to your API Token.

Navigate to _@Resources/includes/piholeconfig.inc_ inside the skin's directory. Open it with a text editor.

Find the PiholeIP variable and enter your PiHole's IP address:<br />
`PiholeIP=127.0.0.1`

### Getting your API Token
1. Log in to your PiHole Admin console (http://pi.hole/admin/index.php)
2. Click Settings on the left
3. Click on the API / Web Interface tab
4. Click "Show API Token" -> "Yes, Show API Token"
5. Copy the Raw API Token. It will look like letters and numbers, with no whitespaces.
6. Locate the APIkey variable in piholeconfig.inc
7. Paste it as follows: 
`APIkey=YOUR_KEY_HERE`
8. Save and close the file. Restart the skin and enjoy full functionality!



***
## GPU Graph
### My GPU Graph is blank!
As of right now, the GPU graph requires you to click on the GPU: text to generate your GPU information from your system. It will create a text file in your skin folder with the name of your GPU. You should only ever need to do this once. 