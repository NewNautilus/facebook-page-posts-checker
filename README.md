[Facebook Page Posts Checker](https://apify.com/apify/facebook-page-posts-checker?fpr=data)

## Features

Fast and easy scraping for Facebook page posts, NO RESIDENTIAL PROXIES required.

Posts sorted by time, from newest to oldest. Expected 6 posts per scroll, maximum amount of posts might randomly vary based on IP, but under any IP or proxy at least 200 posts should be available, confirmed stable output is 500 posts per page.

If original post is not in English OPTIONAL translation added as `translatedText` to output.

## Cost of usage

- [Compute units](https://apify.com/pricing/actors) - 0.06CU per 100 posts or less

## Troubleshooting

Page must be publicly available without login, means you should see page in incognito browser. If page is not available actor will end up woth no results. If you not getting expected amount of posts try to increase "Max retries" in input, if you still unable to get expected posts with 20-30 retries under "Automatic proxy", try to switch proxy groups manually under "Selected proxies" in "Proxy settings" and see which one works (in other words Apify unable to automatically find proxy which works good enough, need to try manually). If none of the above helps please report an issue.

## Input

Provide list of pages and amount of scrolls to do on each page.

```
{
  "pageNames": [ "nintendo" ],
  "scrollsAmount": 3
}
```

## Output

Counters over 1.000 rounded to hundreds, i.e. 1.812 likes will be rounded to 1.800 likes.

Translated video post:

```
{
  "url": "https://www.facebook.com/mallplaza/posts/pfbid0ujRg5TkWErL1k3FdrAnMLdXBHkigXXaDa5ESkLhFNmdd453SdCBP76F3eo1go6Yql",
  "time": "Monday, July 25, 2022 at 3:13 PM",
  "timestamp": "1658787226",
  "likes": 18,
  "comments": 32,
  "shares": 11,
  "text": "Te invitamos al más pegajoso 👀 y entretenido Slime 🤩 en Mallplaza. Ven a vivir esta experiencia por primera vez en Chile😎. Inscríbete aquí  👉https://bit.ly/3PTPxDH ¡Te esperamos con #SlimeEnMallplaza Tobalaba, Norte, Oeste y Alameda!",
  "translatedText": "We invite you to the stickiest 👀 and entertaining Slime 🤩 in Mallplaza. Come live this experience for the first time in Chile😎. Sign up here 👉 https://bit.ly/3PTPxDH\nWe are waiting for you with #SlimeEnMallPlaza Tobalaba, North, West and Alameda!",
  "thumb": "https://scontent-sjc3-1.xx.fbcdn.net/v/t15.5256-10/295455899_187996600316644_765514970925514724_n.jpg?stp=dst-jpg_p280x280&_nc_cat=109&ccb=1-7&_nc_sid=08861d&_nc_ohc=n0UV182dI4wAX9qc06U&_nc_ht=scontent-sjc3-1.xx&oh=00_AT8SXOqTMtjxOb-5fPWFXKKLUVQGoIF5HiMiHDGOrMMHfA&oe=62FD2AFA",
  "isVideo": true
}
```

CSV friendly, optimized for facebook photos sharing:

```
{
  "url": "https://www.facebook.com/Nintendo/posts/5408650062552736",
  "time": "Friday, 24 June 2022 at 07:59",
  "timestamp": "1656082757",
  "likes": 273,
  "comments": 15,
  "shares": 11,
  "text": "",
  "link": "https://www.facebook.com/Nintendo/photos/a.271203266297467/5408649879219421/?type=3",
  "thumb": "https://scontent-lcy1-1.xx.fbcdn.net/v/t39.30808-6/288222081_5408649869219422_7525573473741432066_n.png?stp=dst-png_s526x296&_nc_cat=106&ccb=1-7&_nc_sid=dd9801&_nc_ohc=Ex__XblJPNEAX_MttBn&_nc_ht=scontent-lcy1-1.xx&oh=00_AT_PnlaFfA4080EmLdtmg7J7Vl3auo_8FdGL3iqKX13rwA&oe=62BDEB8D",
  "alt": "May be an anime-style image of text that says \"1 SWITCH FIRE EMBLEM WARRIORS THREE HOPES Available Now W'Fce © Nintendo/ NTELLIGENT SYSTEMS KOEI TECMO GAMESCO, LTD Fire Emblem lintendo Switch rodemarks Nintendo. intendo. Violence Mild Suggestive Themes Alcohol Reference\""
}
```

External image and link cleaned up from facebook redirection:

```
{
  "url": "https://www.facebook.com/apifytech/posts/444823317646334",
  "time": "Wednesday, 22 June 2022 at 07:51",
  "timestamp": "1655909464",
  "likes": 1,
  "comments": null,
  "shares": null,
  "text": "Tired of searching for the right web scraping #developer on #freelancer websites? 👀🔎 There must be a better way to find a specialist for a #datascraping project. We're here to share it:",
  "link": "https://apify.it/3xC6lHW",
  "thumb": "https://blog.apify.com/content/images/2022/06/FB-and-LI_Social-media-images-template-21-1.png"
}
```

`isVideo` means post is video and post URL will be redirected to video URL if you open it in browser, for example `https://www.facebook.com/Nintendo/posts/pfbid02TmVxhqWfdGqoNtjG5K9HhdfLfFAnSFWZDYLiCuKea7H6xBHRbQEWsnP3Eqoi3ZPxl` redirects to `https://www.facebook.com/Nintendo/videos/which-nintendo-game-universe-would-you-like-to-live-in/777293010347663/`

```
{
  "url": "https://www.facebook.com/Nintendo/posts/pfbid02TmVxhqWfdGqoNtjG5K9HhdfLfFAnSFWZDYLiCuKea7H6xBHRbQEWsnP3Eqoi3ZPxl",
  "time": "Tuesday, 14 June 2022 at 11:34",
  "timestamp": "1655231680",
  "likes": 299,
  "comments": 265,
  "shares": 22,
  "text": "Which Nintendo game universe would you like to live in? Comment below with what you think the most popular response is and check back later for the results!",
  "thumb": "https://scontent-lcy1-1.xx.fbcdn.net/v/t15.5256-10/287486551_793789755359832_5952829725540553184_n.jpg?stp=dst-jpg_p280x280&_nc_cat=111&ccb=1-7&_nc_sid=08861d&_nc_ohc=y_NBKTwTzRIAX_klpot&_nc_ht=scontent-lcy1-1.xx&oh=00_AT8t3kLYlTwq76gGB8f1xffRuOmyAMytejC4x943oPh6cA&oe=62BD7906",
  "isVideo": true  
}
```

## Previous version 1

Old version marked as depricated but still internally available to run by name `alexey/facebook-page-posts-checker-v1`

## Integrations and Facebook Page Posts Scraper

Last but not least, Facebook Page Posts Scraper can be connected with almost any cloud service or web app thanks to [integrations on the Apify platform](https://apify.com/integrations). You can integrate with Make, Zapier, Slack, Airbyte, GitHub, Google Sheets, Google Drive, [and more](https://docs.apify.com/integrations). Or you can use [webhooks](https://docs.apify.com/integrations/webhooks) to carry out an action whenever an event occurs, e.g. get a notification whenever Instagram API Scraper successfully finishes a run.

## Using Facebook Page Posts Scraper with the Apify API

The Apify API gives you programmatic access to the Apify platform. The API is organized around RESTful HTTP endpoints that enable you to manage, schedule, and run Apify actors. The API also lets you access any datasets, monitor actor performance, fetch results, create and update versions, and more.

To access the API using Node.js, use the apify-client NPM package. To access the API using Python, use the apify-client PyPI package.

Check out the [Apify API reference](https://docs.apify.com/api/v2) docs for full details or click on the [API tab](https://apify.com/alexey/facebook-page-posts-checker/api) for code examples.