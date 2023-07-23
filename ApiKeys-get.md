# Get APIs

Once the application is loaded in the browser, you should get most of the APIs

<h2 id="fullcontact">Fullcontact</h2>
Generate the APIs from [here](https://support.fullcontact.com/portal/en/kb/articles/lost-api-key)

<h2 id="peopledatalabs">PeopleDataLabs</h2>
Generate the APIs from [aquí](https://www.peopledatalabs.com/signup)

<h2 id="linkedin">Linkedin</h2>
Linkedin changed their authentication process and with that the module in iKy stopped working, but I have found some relatively easy ways to baypass it

### Method 1
All you have to do is log into linkedin in a Firefox browser. Yes, just that iKy will look for the cookies, use it and scrape the information. I hope it works for a long time

### Method 2
iKy can't always extract cookies from browsers

But we can extract them manually

#### Chrome:

- Navigate to Linkedin.com and log in
- Open up the browser developer tools (Ctrl-Shift-I or right click -> inspect element)
- Select the Application tab
- Under the Storage header on the left-hand menu, click the Cookies dropdown and select www.linkedin.com
- Find the li_at and JSESSIONID cookies, and double click the value to select it before copying
- With these values you must fill the apykeys file or from the apikeys section in the frontend (linkedin_li_at and linkedin_JSESSIONID)

#### Firefox:

- Navigate to Linkedin.com and log in
- Open up the browser developer tools (Ctrl-Shift-I or right click -> inspect element)
- Select Storage tab
- Click the Cookies dropdown and select www.linkedin.com
- Find and copy the li_at and JSESSIONID values
- With these values you must fill the apykeys file or from the apikeys section in the frontend (linkedin_li_at and linkedin_JSESSIONID)

<h2 id="twitter">Twitter</h2>

Elon has changed the APIs, limited them considerably. But there is always another way

### Method 1
All you have to do is log into Twitter in a Firefox, Chrome, Brave, Chromium, Opera or Edge browser. Yes, just that iKy will look for the cookies, use it and scrape the information. I hope it works for a long time

### Method 2
iKy can't always extract cookies from browsers. Just fill in the user and password in the "twitter_user" and "twitter_pass" fields of the apikeys section in the frontend or in the "apykeys.json" file

<h2 id="Instagram">Instagram</h2>
Only the user and password of your account must be loaded in the "instagram_user" and "instagram_pass" in apikeys section in the frontend or in the "apikeys.json"

<h2 id="HaveIBeenPwned">HaveIBeenPwned</h2>
Generate the APIs from [here](https://haveibeenpwned.com/API/Key) (Paid)

<h2 id="emailrep">Emailrep.io</h2>
Generate the APIs from [here](https://emailrep.io/key)

<h2 id="leaklookup">Leaklookup</h2>
Generate the APIs from [here](https://leak-lookup.com/api)

<h2 id="spotify">Spotify</h2>
Generate the APIs from [here](https://developer.spotify.com/dashboard/applications)

<h2 id="twitch">Twitch</h2>
Generate the APIs from [here](https://dev.twitch.tv/docs/api/)

<h2 id="twitch">Google CSE</h2>
Generate the APIs from [here](https://developers.google.com/custom-search/v1/overview)
