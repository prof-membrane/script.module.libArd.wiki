There are two ways to use this script with another add-on. It is possible to use this add-on as an information scraper, or as a standalone extension which creates menu items by itself.

### Information Scraper
First of all, please don't use it to poll every page of the website. Mimic the original website/app with it.

You can request every information of the website with it. You can call the following public functions:

`getNew() - returns the 50 latest videos`

`getMostViewed() - returns the 50 most viewed videos`

`getAZ(letter) - returns every show, starting with this letter (a-z and "0-9")`

`getDate(url) - expects an url "http://www.ardmediathek.de/tv/sendungVerpasst?tag='+datum+'&kanal='+id" - note: this will change in the future`

`getSearch(search_string,page)`

`getVideosJson(url,page)`

Every function returns a list of dicts. Each dict contains as much metadata as the scraper could find. Valid dict eintries are "name", "plot", "duration", "mpaa", "fanart", "thumb", "url" and "type". The "type" entry describes the content of the entry. There are three valid ones (for now): "video", "dir" and "nextPage". The "nextPage" flag points to additional content, if available.

`getVideoUrl(videoID,sub=False)`
This function returns "url,subtitle". If there is no url/subtitle available, it will return "False" for the item.