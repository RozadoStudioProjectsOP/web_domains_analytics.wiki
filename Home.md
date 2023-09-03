Welcome to the web_domains_analytics wiki!

## Navigation Bar

At the moment the app has a simple navigation bar which allows to navigate to register and login forms.

![image](https://user-images.githubusercontent.com/83619015/235282909-eca1f439-9b3d-46b8-a4a8-1539b5c6af31.png)

If the user is logged in the bar will show a logout button

![image](https://user-images.githubusercontent.com/83619015/235282981-51d9f34f-f719-487c-bdf5-15e054f9e163.png)

## Main page

The main page is a simple menu with two buttons to Register and Login.

![image](https://user-images.githubusercontent.com/83619015/235283251-abb65934-1b59-487a-8c09-3c9d5e66fcc8.png)

## Scrape Domain
After the user logs in, it will be redirected to the landing page. Here, the user can search for a web URL to be scraped and analyze the obtained data. 

The introduced URL will be passed to the backend and then processed by the scraper (this process could take a few minutes). The results will go the the database, and then imported to the front end.  
In the case the input URL already exists in the data base, it won't be necessary to scrape it again. 

![image](https://github.com/RozadoStudioProjectsOP/web_domains_analytics/assets/83619015/4591963a-1c67-47f1-92e3-fb90519b42fb)

## Charts

At the moment the data obtained is outputted in 3 different charts:
- A pie chart that shows a classification of the URL's common topics.

![image](https://github.com/RozadoStudioProjectsOP/web_domains_analytics/assets/83619015/99110a9d-a73f-423a-b103-4d3e4018a34a)

- A histogram that shows the top 10 words, bigrams, trigrams and Name Entities.

![image](https://github.com/RozadoStudioProjectsOP/web_domains_analytics/assets/83619015/aea1b8c0-e45b-4e83-a956-2c400844b221)

- A radar chart that shows the sentiment analyzed from the URL words.

![image](https://github.com/RozadoStudioProjectsOP/web_domains_analytics/assets/83619015/7e5b2f53-b4b2-4229-802f-f838da436061)
 

 