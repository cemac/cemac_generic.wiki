Google maps have a new API key (July 2018) to use maps in web pages.

## Proposed CEMAC "free" method ##

This can be used for small projects and for development whereby once ready the project owner would provide a key.

1. For each project create a [google account](https://accounts.google.com/signup/v2/webcreateaccount?service=cloudconsole&continue=https%3A%2F%2Fcloud.google.com%2Fmaps-platform%2Fpricing%2F%3Fapis%3Dmaps%26refresh%3D1&flowName=GlifWebSignIn&flowEntry=SignUp&nogm=true) with a different email. *can use the same card details* 
   *  e.g. cemachelenunresp@gmail.com will hold the API key  for UNRESP maps
2. Set up daily quotas to match free limits e.g. 900/day for js API (plotting on map) 
   * in API platform click APIS, details on your API and set a daily limit to 900.
   * Only one should be used per project, adjust limits accordingly 
3. Secure Key by setting http refferal from desired site only
3. Use the key in project e.g. 
 ```html
  <iframe width="600" height="450" frameborder="0" style="border:0"
 src="https://www.google.com/maps/embed/v1/view?center=...&zoom=...&key=..." allowfullscreen></iframe>  
 ```
4. An example of this in use is in the UNRESP_FORECASTING repository
5. If this is in use it would be good practice to include a notice that after 25,000 loads this won't display
6. implement e.g gmplot.GooglePlotter(apikey='<key>')

**NB DO NOT VERSION CONTROL THE API KEYS**

[FREE QUOTA LIST](https://cloud.google.com/maps-platform/pricing/sheet/) 

<hr>

# USING GOOGLE API KEYS IN HTML #

**DO NOT VERSION CONTROL**

The following information was taken from [this helpful gist](https://gist.github.com/derzorngottes/3b57edc1f996dddcab25)

1. If you have already pushed commits with sensitive data, follow this guide to remove the sensitive info while 
retaining your commits: [https://help.github.com/articles/remove-sensitive-data/](https://help.github.com/articles/remove-sensitive-data/)

2. In the terminal, create a config.js file and add
```javascript
var config = {
  MY_KEY : '123456',
  SECRET_KEY : '56789',
  KEY_2 : '101010'
}
```
nothing else.

3. In your HTML file, add a script link to this file BELOW your jQuery script but ABOVE your own script file links:
```html
<script type='text/javascript' src='config.js'></script>
<script type='text/javascript' src='script.js'></script>
```
4. In your javascript/jquery file (probably script.js), declare variables that point to your API keys in the config file like so. Note that the 'config' here refers to the object called 'config', NOT to the file config.js:
```javascript
var mykey = config.MY_KEY;
var secretkey = config.SECRET_KEY;
```
5. Be sure to replace every instance of the API keys with these new variables. E.g. if you had:
```
url: 'https//www.whatever.com/?query&sig=12345'
Now you will have:
url: 'https://www.whatever.com/?query&sig=' + mykey
```
6. **add config.js to `.gitignore`**

7. git commit and push like normal ensuring `config.js` is not version controlled

<hr>

## Current APIs ##

Set with limits to prevent charging - using Helen's personal card. The accounts can easily be transferred as only linked to one project and the card details would need to be updated.

CEMAChelenUNRESP@gmail.com - UNRESP

CEMACLivingLabDataApp@gmail.com - Living Lab