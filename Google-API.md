Google maps have a new API key (July 2018) to use maps in web pages.

## Proposed CEMAC "free" method ##

This can be used for small projects and for development whereby once ready the project owner would provide a key.

1. For each project create a google account with different email and billing card *suspected*
   *  e.g. cemachelenunresp@gmail.com will hold the API key  for UNRESP maps
2. Set up daily quotas to match free limits e.g. 900/day for js API (plotting on map) 
   * in API platform click APIS, details on your API and set a daily limit to 900.
   * Only one should be used per project, adjust limits accordingly 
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