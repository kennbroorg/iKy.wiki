# Get APIs

Once the application is loaded in the browser, it should get most of the APIs and/or session cookies from the browser.
Below is a table with all the fields to fill out

|   **Module**   | **Status** | **Field in apikey** | **Description** |
| :------------- | :--------: | :--------- | :--------- |
| Fullcontact    | :octagonal\_sign: |  | Discontinued |
| PeopleDataLabs | :ok: | peopledatalabs\_key | :free: API **Free**. Explained [here](https://gitlab.com/kennbroorg/iKy/-/wikis/APIs/ApiKeys-get#peopledatalabs) |
| Linkedin | :ok: | linkedin\_li\_at / linkedin\_JSESSIONID [\(***\)](https://gitlab.com/kennbroorg/iKy/-/wikis/APIs/ApiKeys-get#postdata) | :free: Cookie browser(:cookie:) method. Explained [here](https://gitlab.com/kennbroorg/iKy/-/wikis/APIs/ApiKeys-get#linkedin) |
| Twitter        | :ok: | twitter\_user / twitter\_pass [\(***\)](https://gitlab.com/kennbroorg/iKy/-/wikis/APIs/ApiKeys-get#postdata) | :free: Cookie browser(:cookie:) or user/pass. Explained [here](https://gitlab.com/kennbroorg/iKy/-/wikis/APIs/ApiKeys-get#twitter) |
| Instagram      | :ok: | instagram\_user / instagram\_pass [\(***\)](https://gitlab.com/kennbroorg/iKy/-/wikis/APIs/ApiKeys-get#postdata) | :free: Cookie browser(:cookie:) or user/pass. Explained [here](https://gitlab.com/kennbroorg/iKy/-/wikis/APIs/ApiKeys-get#instagram) |
| HaveIBeenPwned | :ok: | haveibeenpwned\_key |:heavy\_dollar\_sign: API **Paid**. Explained [here](https://gitlab.com/kennbroorg/iKy/-/wikis/APIs/ApiKeys-get#haveibeenpwned) |
| Emailrep       | :ok: | emailrep\_key | :free: API **Free**. Explained [here](https://gitlab.com/kennbroorg/iKy/-/wikis/APIs/ApiKeys-get#emailrep) |
| Leaklookup     | :ok: | leaklookup\_key | :free: API **Free**. Explained [here](https://gitlab.com/kennbroorg/iKy/-/wikis/APIs/ApiKeys-get#leaklookup) |
| Spotify        | :ok: | spotify\_client\_id / spotify\_client\_secret | :free: API **Free**. Explained [here](https://gitlab.com/kennbroorg/iKy/-/wikis/APIs/ApiKeys-get#spotify) |
| Twitch         | :ok: | twitch\_client\_id / twitch\_client\_secret | :free: API **Free**. Explained [here](https://gitlab.com/kennbroorg/iKy/-/wikis/APIs/ApiKeys-get#twitch) |
| CSE (Google)   | :ok: | cse\_api\_key / cse\_cx |:free: API **Free**. Explained [here](https://gitlab.com/kennbroorg/iKy/-/wikis/APIs/ApiKeys-get#cse) |
| Reddit         | :warning: |  | In revision |

<h2 id="postdata">(***) Read this, please</h2>
The fields in apikey.json or in apikey section inside interface for theses **API**s could not be loaded if you have an active session in your browser. You could left this field in blank

<h2 id="peopledatalabs">PeopleDataLabs</h2>
Generate the APIs from [here](https://www.peopledatalabs.com/signup)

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

<h2 id="haveibeenpwned">HaveIBeenPwned</h2>
Generate the APIs from [here](https://haveibeenpwned.com/API/Key) (Paid)

<h2 id="emailrep">Emailrep.io</h2>
Generate the APIs from [here](https://emailrep.io/key)

<h2 id="leaklookup">Leaklookup</h2>
Generate the APIs from [here](https://leak-lookup.com/api)

<h2 id="spotify">Spotify</h2>
Generate the APIs from [here](https://developer.spotify.com/dashboard/applications)

<h2 id="twitch">Twitch</h2>
Generate the APIs from [here](https://dev.twitch.tv/docs/api/)

<h2 id="cse">Google CSE</h2>
Generate the APIs from [here](https://developers.google.com/custom-search/v1/overview)
