Welcome to the web-scraping wiki!

## # Web scraping using Selenium and Python

Let's get started: 

* What is selenium
* Which component of selenium is used for web scraping?
* How to download web driver?
* How to extract web elements?
* How to call web elements in Python script? 
* What are the challenges involved?

### What is Selenium?
Selenium is an open source tool, which is used for automate web application testing. 
1. Test scripts can be written in any language such as Java, Python, C# , Ruby etc.
2. Test scripts can be carried out on any browser such as Chrome Mozilla, IE etc.

### Which component of selenium is used for web scraping?
Selenium Web driver is mainly used for web scraping because it is easy to use and it can directly communicate between code and web browser.

### How to download web driver?
In this example, I am using Chrome and hence the it can downloaded from: [Web driver](https://chromedriver.chromium.org/downloads)
* PS: Make sure to download the version that you are currently using. Otherwise, you may get web driver compatibility issues

 ### How to extract web elements?
1. The most challenging and fun part. It is challenging based on the website you choose. 
3. The most important task is to identify the page html elements and create an [Xpath expression](https://www.w3schools.com/xml/xml_xpath.asp)

In this example I would like to scrape medium website and below are the steps that I would like to automate:
* Open medium website
* Navigate to "Data Science" menu item
* List all articles posted today
* Scrape the first and second posts

> The key thing to remember is to identify html elements of our steps and write the script to automate


