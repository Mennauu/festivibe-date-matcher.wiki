
> Fetch an external API from the server and render that data in the templating engine.

## The idea

For this project I would like to use an API to retrieve Festival Data. The data I want to receive is:
* name
* description
* date
* location

If this data isn’t real time, I want to build something that would run at certain times, to update this data.

## The research

I started looking for an API that was able to provide me with the data I wanted. After some googling, I found a service called SongKick. 

SongKick provides an API with different endpoints to connect with. You are able to find calendars of artists, venue’s, metro area’s and user calendars. SongKick also showed some example data out of the API, with the data I wanted to use. I registered an account and applied for an API Key.

After two days, I received a response from SongKick. In this response, they mentioned that I had to provide even more information about our plans of use. Also they pointed out to some terms of use, which I didn’t like that much.

```
Thanks for your interest in the Songkick API.

Please could you give us a bit more detail about what you’re planning on building and how it would use our data? Please include:

- What you want to build and how it will use our data
- Who your application will be made available to
- If this application is for educational purposes only
- Disclose if you have any plans to generate any type of revenue with your application, directly or indirectly

Please also note that access to our API is covered by our standard terms of use which include:
- Songkick is the exclusive live music data partner for the service.
- Please provide a link from each event listed to the corresponding Songkick event page.
- Clearly attribute Songkick as the provider of concert data with the “Concerts by Songkick” logos found in section 2. (‘Attribution Requirements’) of our terms of use.

For our full terms of use please see http://www.songkick.com/developer/api-terms-of-use

Let us know if that works with your plans, 
Thanks,
```

I didn’t fancy the following rule of the terms of use:
```
- Please provide a link from each event listed to the corresponding Songkick event page.
```
This means that I had send a lot of traffic to their website. It sounds a bit selfish, but I actually don’t want to contribute to their success. I had to find a new solution.

<hr>

After some new research, I stumbled over a site called **Festival Fans**. Festival Fans has an overview of all the upcoming websites, including the data I was looking for. When I started to look in their source code, I found something interesting, and **very useful**! 

Festival Fans uses a technique to enrich their events with more data for search engines. After every rendered festival, there is a script tag with JSON data in it. The data included the requirements I was looking for, and I started to think about a way to retrieve this data. 

```Javascript
{"@context":"http:\/\/schema.org","@type":"Event","name":"Reinier Zonneveld All Kingsnight LIVE","description":"Update 23-03: dit evenementen kan niet doorgaan vanwege het coronavirus. Reinier Zonneveld All Kingsnight (LIVE) 2020 Altijd al een techno feestje van hoog niveau willen pakken tijdens Koningsnacht? Kom dan op 26 april naar Complex in Maastricht! Reinier Zonneveld draait daar van 23:00 &#8211; 05:00 een Live-set die je niet wilt missen! Tickets UPDATE: Dit feestje is helaas uitverkocht en we geven je het advies [&hellip;]","url":"https:\/\/festivalfans.nl\/event\/reinier-zonneveld-all-kingsnight-live\/","image":"https:\/\/festivalfans.nl\/wp-content\/uploads\/2020\/01\/Reinier-Zonneveld-50x50.jpg","startDate":"2020-04-26T23:00:00+00:00","endDate":"2020-04-26T23:00:00+00:00","location":{"@context":"http:\/\/schema.org","@type":"Place","name":"Complex Maastricht","address":{"@context":"http:\/\/schema.org","@type":"PostalAddress","addressLocality":"Maastricht"},"geo":{"@context":"http:\/\/schema.org","@type":"GeoCoordinates","latitude":"50.8522676","longitude":"5.697638"}},"organizer":{"@context":"http:\/\/schema.org","@type":"Person","name":null,"url":null},"offers":{"@context":"http:\/\/schema.org","@type":"Offer","price":"30.00","priceCurrency":"EUR","priceSpecification":"30.00","url":null,"availability":"http:\/\/schema.org\/InStock","validFrom":"2020-01-13T09:15:21+00:00"},"performer":{"@context":"http:\/\/schema.org","@type":"Person","name":null},"eventStatus":"https:\/\/schema.org\/EventCancelled"}
```

### Data scraping