# Prayer Times Calculation

Prayer times are calculated using [adhan npm](https://www.npmjs.com/package/adhan). Read more on prayer times calculation [here](https://en.wikipedia.org/wiki/Salah_times) or [here](http://praytimes.org/)

### Mode

`Default` -> Set prayer times calculation to default (initial value) \
`Manual` -> Modify the prayer times calculation with options given (Use this if it is inaccurate)

### Calculation method

Selection of some predefined calculation method

### Madhab

Select madhab to use

### High latitude adjustment

Select predefined adjustment use to adjust high latitude

### Adjustment

You can set offset for each prayer times by setting the adjustment here. (+ add the time, - minus the time, default `0`)

# Reminder

### Minutes before

Set a reminder before each prayer. (Default `15`)

### Minutes after

Set a reminder after each prayer. (Default `15`)

### Reminder before

Notify when in the set time before each prayer. (Default `checked`)

### Reminder after

Notify when in the set time after each prayer. (Default `checked`)

### Reminder On Time

Notify when the time for each prayer. (Default `checked`)

### Early reminder

Shows early reminders based on the minutes set before. (Default `checked`)

### Adhan

Play adhan or not. (Default `unchecked`)

### Popup

Shows notification/reminder along with a message box that pops up in the center of the screen. (Default `unchecked`)

### Adhan path

Set adhan's mp3 file

# Timezone

### Mode

`Auto` -> Auto set timezone \
`Manual` -> Set timezone manually

### Timezone

The timezone to be used to show the prayer times

# API Key

### Mode

`Auto` -> Use default API key \
`Manual` -> Enter your own API key that you get from [Freegoip](https://freegeoip.app/)

### Key

Enter your own API key that you get from [Freegoip](https://freegeoip.app/). You can verify the API key by pressing the magnifier icon on the textbox.

# Location

What's important for this user option is the `latitude` and `longitude` values. They are used to get the prayer times.

### Mode

`Auto` -> Detect Location automatically \
`Manual` -> Set location manually

### City

Set the city name. You can verify the city name by pressing the magnifier icon on the textbox. Doing so will fill the latitude and longitude textbox based on the city get.

### Latitude

Latitude of your location/city. You can get it on Google maps/other maps application or by searching for the city name.

### Longitude

Longitude of your location/city. You can get it on Google maps/other maps application or by searching for the city name.

# Other

### Theme

Available themes are `dark` and `light`. The app will detect automatically on first-time run/initial setup.

### Hijri calendar offset

Offset for hijri calendar. (Default `-1`)

### Startup options

- Run app on PC Startup (Default `checked`)
- Check for update on app startup (Default `checked`)

### Clock style

Select between `AM/PM` or `24h` (Default `AM/PM`)

### Time sync

- Detect local time change\
  Will try to detect if local PC time has changed.
