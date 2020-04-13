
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

Now that I found out about the data of Festival Fans, I had to think about a solution to get this data into my server. I had to scrape the script tags from the pages and parse them to useful data. Scraping data can be done in several ways. I found 2 solutions which I could use:
* Cheerio with Axios
* Puppeteer

#### Cheerio with Axios
The first method I found was a combination of two packages. Axios is used to get the source code from an external link. With Cheerio, it could be possible to get the data I wanted. The way you can get the data out of the Axios call is with a syntax based on jQuery. I never experimented with jQuery before, and I was actually hoping to never having to. Nowadays, jQuery belongs to the #oldManStack, and I don’t wanted to start learning a syntax which I would never use again.

#### Puppeteer
The second solution I found was Puppeteer.
> Puppeteer is a Node library which provides a high-level API to control headless Chrome or Chromium over the DevTools Protocol. It can also be configured to use full (non-headless) Chrome or Chromium.

One of the cool things about this description is the word _headless_.
Using a headless browsers means that you are browsing the web without a Graphic User Interface. At first, Axios & Cheerio could do the same thing as Puppeteer, retrieve data. Puppeteer has actually some more benefits. Since it was using a headless browser, websites can harder detect if you are a robot or not. Also some cool features of Puppeteer are:
*	Generate screenshots and PDFs of pages.
* Crawl a SPA (Single-Page Application) and generate pre-rendered content (i.e. "SSR" (Server-Side Rendering)).
* Automate form submission, UI testing, keyboard input, etc.

You can create tasks for puppeteer to click through certain pages, to find the data you want. Puppeteer is created by Google developers, which tells me the code is validated.
This convinced me to use Puppeteer over Axios with Cheerio.


### Daily updates

I wanted to create something that would fetch the data at a certain time the day. The festival data I would scrape from the Festival Fans page is based on the last 5 results. I wanted to update this daily. After some research, I found out a technique which lets me do this.

This technique was called a Cron Job. A Cron job makes it possible to set a certain time or day to run a function. This function will run at the times the cron job is activated. After reading the documentation, I figured out how to use this technique. 
``` javascript
// Job starts when clock hits the 0 hour, the 0 minute
const job = cron.job('0 0 * * *', () => {
  setFestivalData()
})
export default job.start()
```	
The cron.job() function has a parameter, and a function which will be executed. The executed function can be anything, but the parameter has some rules coming with it.
For example:
``` javascript
const job = cron.job(‘1 2 3 4 5’, () => {

// A = 1 = minute of the hour, (**:01)
// B = 2 = hour of the day, (02:01)
// C = 3 = day of the month, (3th day, 02:01)
// D = 4 = month of the year, (3th of April, 02:01)
// E = 5 = day of the week, which is overwritten by the previous parameters
```
With the parameter ```const job = cron.job('0 0 * * *’``` I make sure the cron.job starts every day at 00:00

## The understanding

The code starts with:
```javascript
import cron from 'cron'
import puppeteer from 'puppeteer'

import musicGenres from '../../data/genres.json'
import Festival from '../../database/models/festival.js'
```

First I import cron and Puppeteer, both from NPM. These two packages will be used to schedule a function and to scrape a website.

After that I import a JSON file, named as musicGenres. This file contains all the genres we use in FestiVibe, and do correspond with the genres used by Festival Fans. After that I import the **Mongoose** schema, to update the database. I will come back to this later on.

Then I continue with:
```javascript
// Job starts when clock hits the 0 hour, the 0 minute
const job = cron.job('0 0 * * *', () => {
  setFestivalData()
})

Festival.findOne().then(latestFestival => {
  const latestFestivalUpdate = latestFestival ? Number(latestFestival.timestamp) : null
  const day = 1000 * 60 * 60 * 24
  const isRecentlyUpdated = Date.now() - day < latestFestivalUpdate

  if (!isRecentlyUpdated || !latestFestivalUpdate) {
    setFestivalData()
  }
})

export default job.start()
```
The first code block is calling the cron job function. If the clock hits 00:00, the function ```setFestivalData()``` will be called. It could happen that the server has been sleeping, which can happen if it is not visited in a while. This can be the case when hosting on Heroku, and you don’t want to pay for an active Dyno. If this is the case, it could happen that the festival data is older than 1 day, and therefore outdated. With the following code I check the database for the last entry in the database. This entry has an timestamp of the last time it’s updated. If the timestamp is older than 1 day, or there is no database entry found, ```setFestivalData()``` will also be called.

The ```setFestivalData()``` function starts with:
```javascript
const setFestivalData = async () => {
  try {
    puppeteer.launch().then(async browser => {
      const page = await browser.newPage()
```
As you can see, the function as an async function. This means that I can use async await to handle code which still has to be completed. There is a change that Puppeteer could ran into some errors. Therefore I use a try / catch block, to handle this. At last I tell Puppeteer to open a new page, where I can start the scraping.

The code continues with:
```javascript
let mergedData = []

      for (const [i, genre] of musicGenres.entries()) {
        await page.goto(`https://festivalfans.nl/events/${genre}/`)

        const data = await page.evaluate(() =>
          [...document.querySelectorAll('div.ev2page script')].map(elem => elem.innerText),
        )

        const shortenedData = data.slice(0, 5)
```
At the top of, I declare a variable where I will store all the scraped data in, before I send it to the database. After that, I need to scrape 11 different pages. That’s the reason why I use the for of loop. This loop will loop over all genres. I give it two parameters, one of them is the name of the genre and the other one is the index of the loop. This is useful to see if the loop is on the last index.

After that, I tell Puppeteer to go to a specific link, which in my case will be looped over. 
On that page, I will grab the content I need with the ```evaluate()``` function. In this function use the querySelector to get the right containers, with the script tags. The data in this script tag will be retrieved with the innerHTML function, and will be returned all together to the data variable.

I only want the first 5 festivals, so therefore I shorten the data array to the first five elements.

After that I need to clean this array, and I do that like this:
```javascript
shortenedData.forEach(entry => {
          const parsedData = JSON.parse(entry)
          const { name: festivalName, description, startDate } = parsedData
          const { name: locationName } = parsedData.location
          const { addressLocality: address } = parsedData.location.address
          const { latitude, longitude } = parsedData.location.geo
          const { price, priceCurrency } = parsedData.offers
```
Once again, I loop over all entries of this array. The data I received is JSON, and I need to parse this in order to strip it. After that I use a desctructuring method to get all the needed data in a variable.

After the restructuring, I want to setup the object that I want to return, as follows:
```javascript
// ISO date to timestamp https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/parse
          const newData = {
            genre: genre,
            data: {
              festivalName,
              description,
              startDate: Date.parse(startDate),
              location: {
                locationName,
                address,
                latitude,
                longitude,
              },
              price,
              priceCurrency,
            },
          }

          mergedData.push(newData)
          return
        })
```
The data will be restructured the way I want it to be. For the startDate, I use a ```Date.parse()``` function to convert the ISO date to a useable timestamp. After creating this new object, I push the object in the earlier mentioned mergedData array.

Now that I get this mergedData array filled, I want to store it. This happens as follows:
```javascript
// when done with all loops
        if (i + 1 === musicGenres.length) {
          const timestamp = Date.now()

          // delete all old festivals
          Festival.collection.drop()
          const newFestival = new Festival({ timestamp, festivals: mergedData })

          // update new festivals
          newFestival.save()
        }

```
As soon as the index of the ```for of``` loop is equal to the length of musicGenres, this code block will be read. I create a timestamp of the current time, to check later on if the data is older than one day. After that I delete the previous festival data out of the database. I create a new variable called newFestival to store the combined data. This variable will be saved in the database using ```newFestival.save()```.

Saving the data in the database will be done with Mongoose. With mongoose you can create a schema of the data you will be saving in the database. This way will be sure that you get the right input types in your data collection. The schema I created looks like this:
```javascript
const festivalSchema = new mongoose.Schema({
  timestamp: Number,
  festivals: [
    {
      genre: String,
      data: {
        festivalName: String,
        description: String,
        startDate: Number,
        location: {
          locationName: String,
          address: String,
          latitude: String,
          longitude: String,
        },
        price: String,
        priceCurrency: String,
      },
    },
  ],
})

```

Using a schema was also a topic to choose. I never used Mongoose before, but I am happy that I have now. I can see the benefits of using it, and calling or storing data is also a lot easier and safer.

After all this, Puppeteer can be closed, and that will be done like this:
```javascript
await browser.close()
    })
  } catch (error) {
    console.log(error)
  }
}
```

To close puppeteer, you need to call the function browser.close(). After that I use the catch block to log the errors I have ran into. In the future, I will make this a bit more useful.