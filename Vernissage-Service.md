# About

Vernissage is derived from a French word meaning “preview of an art exhibition”. Our vernissage service offers APIs to create preview for a given URL. Below is an example of how preview of a URL looks like (it depends on how clients consuming the API display it):

Sample preview for the URL: http://www.ciscolive.com/us/

[[images/vernissage.png]]
 
Our API gives JSON response, which includes title, description, thumbnail and the original URL, consuming which something similar to the above could be developed.

# Vernissage Apis

### Sample GET Preview Request:

**Request param:** 
* **url** : URI (required)

        http://vernissage.herokuapp.com/preview?url=http://www.ciscolive.com/us/

### Sample GET Preview Response:

    {
    title: "Cisco Live 2016 Las Vegas - July 10-14, 2016",
    description: "Cisco Live US 2016 is the industry's premier education and training event for IT, networking, and    communications professionals.",
    image_url: "http://www.ciscolive.com/us/wp-content/themes/cisco/dcc/cisco-live-las-vegas-2016-960x450.jpg",
    original_url: "http://www.ciscolive.com/us/"
    }


### Sample GET Preview Request with Suggestions 

The GET preview request with the request param “enableSuggestions=true”, gives the preview response along with few links related to the original URL

**Request params:** 
* **url**: URI (required)
* **enableSuggestions**: boolean (optional, by default false)

        http://vernissage.herokuapp.com/preview?url=http://www.ciscolive.com/us/&enableSuggestions=true

### Sample GET Preview Response with Suggestions:

    {
	"title": "Cisco Live 2016 Las Vegas - July 10-14, 2016",
	"description": "Cisco Live US 2016 is the industry's premier education and training event for IT, networking, and communications professionals.",
	"image_url": "http://www.ciscolive.com/us/wp-content/themes/cisco/dcc/cisco-live-las-vegas-2016-960x450.jpg",
	"original_url": "http://www.ciscolive.com/us/",
	"related_links": [{
		"title": "Cisco Live 2016 Registration - Cisco Live US 2016",
		"url": "http://www.ciscolive.com/us/registration-packages/"
	}, {
		"title": "Home - Cisco Live Global Events",
		"url": "https://www.ciscolive.com/"
	}, {
		"title": "Activities and Events - Cisco Live US 2016",
		"url": "http://www.ciscolive.com/us/activities/events/"
	}]
    }

### Sample POST multi preview Request:

This Api returns back a list of preview responses, given a list of urls in the request. This will be a POST request due to maximum number of characters in a URL restriction in the browsers. We could either do a curl request to this Api or use any REST client by providing a list of URLs

**Request Body:**
* **url** : list

**Request Param:**
* **enableSuggestions**: boolean (by default false)

        curl  -s -i -X POST -H "Content-Type: application/json" -d '[{"url": "http://www.ciscolive.com/us/"},{"url":"https://www.youtube.com/watch?v=A8eW3geQmes"}]}' https://vernissage.herokuapp.com/preview?enableSuggestions=true)

### Sample POST multi preview Response:

    [{
	"title": "Cisco Live 2016 Las Vegas - July 10-14, 2016",
	"description": "Cisco Live US 2016 is the industry's premier education and training event for IT, networking, and communications professionals.",
	"image_url": "http://www.ciscolive.com/us/wp-content/themes/cisco/dcc/cisco-live-las-vegas-2016-960x450.jpg",
	"original_url": "http://www.ciscolive.com/us/",
	"related_links": [{
		"title": "Cisco Live 2016 Registration - Cisco Live US 2016",
		"url": "http://www.ciscolive.com/us/registration-packages/"
	}, {
		"title": "Home - Cisco Live Global Events",
		"url": "https://www.ciscolive.com/"
	}, {
		"title": "Activities and Events - Cisco Live US 2016",
		"url": "http://www.ciscolive.com/us/activities/events/"
	}]
    }, {
	"title": "Cisco DX Series Demo: Cisco Live, Rowan Trollope Collaboration Keynote - YouTube",
	"description": "Rowan Trollope, SVP/GM Collaboration Technology Group, wants to clean up your desk, so his brilliant team from around the world has spent countless hours des...",
	"image_url": "https://i.ytimg.com/vi/A8eW3geQmes/maxresdefault.jpg",
	"original_url": "https://www.youtube.com/watch?v=A8eW3geQmes",
	"related_links": [{
		"title": "Cisco DX80 Demo | Cisco Live US 2014 Keynote - YouTube",
		"url": "https://www.youtube.com/watch?v=CHaXmG0y5bE"
	}, {
		"title": "Cisco Collaboration Meeting Room Demo: Cisco Live, Rowan ...",
		"url": "https://www.youtube.com/watch?v=Rt8pA1znO2Y"
	}, {
		"title": "New Cisco DX80 & DX70 Collaboration Demo - YouTube",
		"url": "https://www.youtube.com/watch?v=3CgKREdeoec"
	}]
    }]

### **Contributors:** <br> 
Vaibhav Bhatnagar (vaibbhat@cisco.com) <br>
Ravali Nadella (rnadella@cisco.com)
