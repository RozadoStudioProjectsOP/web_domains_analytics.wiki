Welcome to the web_domains_analytics wiki!

## Navigation Bar

At the moment the app has a simple navigation bar which allows to navigate to register and login forms.

![image](https://github.com/RozadoStudioProjectsOP/web_domains_analytics/assets/83619015/104830de-772e-4acd-a7dc-900888eb3654)

If the user is logged in the bar will show a logout button

![image](https://github.com/RozadoStudioProjectsOP/web_domains_analytics/assets/83619015/c7d8937a-147d-46b6-af86-e43e8f99d783)

## Intro page

The Intro page is a simple presentation of the app, with some content demo.

![image](https://github.com/RozadoStudioProjectsOP/web_domains_analytics/assets/83619015/bd221475-c2af-498a-b262-1c7d9186ce98)

![image](https://github.com/RozadoStudioProjectsOP/web_domains_analytics/assets/83619015/c4a8a948-d335-4705-badf-bb276a2eea3b)

## Login and Register
User can register and login with a form or social media.

![image](https://github.com/RozadoStudioProjectsOP/web_domains_analytics/assets/83619015/796753f4-7b58-4b49-aedc-076a278adebe)

## Scrape Domain
After the user logs in, it will be redirected to the landing page. Here, the user can search for a web URL to be scraped and analyze the obtained data. 

The introduced URL will be passed to the backend and then processed by the scraper (this process could take a few minutes). The results will go the the database, and then imported to the front end.  

In the case the input URL already exists in the data base, it won't be necessary to scrape it again. 

The user can choose between a 1-page scrape or a deep scrape. Another option is to scrape using the local PC or using an external server.

![image](https://github.com/RozadoStudioProjectsOP/web_domains_analytics/assets/83619015/ba3cfef8-fd97-4507-8b61-27c2df1f253a)

## Charts

At the moment the data obtained is outputted in 3 different charts:
- A histogram that shows the top 10 words, bigrams, trigrams and Name Entities.

![image](https://github.com/RozadoStudioProjectsOP/web_domains_analytics/assets/83619015/254a688f-73dd-4b12-8eef-029035757ca2)

- A pie chart that shows a classification of the URL's common topics.

![image](https://github.com/RozadoStudioProjectsOP/web_domains_analytics/assets/83619015/99110a9d-a73f-423a-b103-4d3e4018a34a)

- A radar chart that shows the sentiment analyzed from the URL words.

![image](https://github.com/RozadoStudioProjectsOP/web_domains_analytics/assets/83619015/7e5b2f53-b4b2-4229-802f-f838da436061)

- A half pie chart displaying positive and negative sentiment data.

![image](https://github.com/RozadoStudioProjectsOP/web_domains_analytics/assets/83619015/a21ba06d-a5a9-4fea-89fb-4137f29ce362)

 

 