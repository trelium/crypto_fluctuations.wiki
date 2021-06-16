
Developed by Jacopo Mocellin, Riccardo Improta

University of Trento - June 2021


## Welcome to the crypto_fluctuations wiki!

The code in this project is generally well commented, but if you want to have an overlook of what each different file is doing, this Wiki will help you navigate our source code.

##### Table of Contents  
* [Running the code](#running)
* [servinglayer.py: Telegram Bot Serving Layer for Cryptocurrency Predictor ](#servinglayer)  
* [projecttoolbox.py: Project Toolbox: project-wide utility functions](#projecttoolbox) 
* [predictor.py: Cryptocurrency Price Trend Predictor](#predictor)
* [notifier.py: MQTT Subscriber and Notification sender](#notifier)
* [historicingestion.py: Data Ingestion: MQTT Subscriber and SQL inserter](#historicingestion)
* [database.py: Database Management Utilities for Cryptocurrency Predictor](#database)
* [apihistoricprices.py: CoinGecko API price history Scraper and MQTT Publisher](#apihistoricprices)
* [apicurrentpercentages.py: CoinGecko API Current Price Scraper and MQTT Publisher](#apicurrentpercentages)


<a name="running"/>

---------------------------------------------------------------- 


## Running the code

This project offers different services that can be run separately:
* For the first setup, it is recommended to populate the database to ensure correct predictions. To do so, run the script _first-history-scraping.py_ before (or together with) _historicingestion.py_ .

* These two services should be run sequentially once a day (preferably at 00:01 GMT+0, given that the "closing day" for cryptos is at midnight GMT+0)
    * _apihistoricprices.py_ is used to scrape the price histories and publishes the in a customized 	scraper/<name of the crypto> topic
    * _historicingestion.py_ subscribes to the aforementioned topics and loads the data in a Microsoft SQL 	Server table
    * _predictor.py_ makes the price predictions for the current day.

* These three services will run until manually stopped:
	* _apicurrentpercentages.py_ calculates the daily price percentage change of each crypto and sends them in 	a 	"percentagechange" MQTT Topic
	* _notifier.py_ subscribes to the "percentagechange" topic, filters which user should be notified and 	sends the notifications.
	* _servinglayer.py_ is used to start the telegram bot.

The MQTT services run at QOS 1, as such they can be run synchronously or asynchronously.

The other services, _predictor.py_,_projecttoolbox.py_ and _database.py_ , manage some back-end processes and as such it is not necessary for the user to run them.

### Environment

This project requires Python 3.


### Requirements

The libraries defined in the `requirements.txt` file should be installed.

```bash
pip install -r requirements.txt
```

---------------------------------------------------------------- 
<a name="servinglayer"/>

## servinglayer.py 
### Telegram Bot Serving Layer for Cryptocurrency Predictor

Functionalities included:
* Acquiring price prediction preferences from the user 
* Setting persistent states and settings for each user  

----------------------------------------------------------------
<a name="projecttoolbox"/>

## projecttoolbox.py 
### Project Toolbox: project-wide utility functions

This module contains utility functions that need to be called by multiple other files.
Functions currently included:
* sanitizecoinput: Checks if the input list contains only coins that are listed in the CoinGecko API. 
* savesupportedcoins: saves the supportedcoins in a json for fast lookup - we noticed that the API is not as fast as just loading the json, so that is why we're using this system.

----------------------------------------------------------------
<a name="predictor"/>

## predictor.py
### Cryptocurrency Price Trend Predictor

Script taking care of computing price trend predictions for the Cryptocurrency Predictor service. 

Functionalities include:
* Ingesting time series data for a set of cryptocurrencies
* Computing bullish/bearish market condition for each crypto
* Saving results to a specified storage


----------------------------------------------------------------
<a name="notifier"/>

## notifier.py 
### MQTT Subscriber and Notification sender

This scripts acts as the subscriber of the "percentagechange" MQTT topic.
After that it processes the messages by looking which user should be notified about change of prices and sends a notification to that user.

Core features:
* Subscribes to the mqtt topic with a static client id.
* Sends a notification to the user for each given crytpo if:
    * their desired percentage of change has been met
    * they have "active" in the dbo.users set as TRUE
    * No notification for this crypto has been sent to the user today (used to not overload the user with information)
Other functionalities:
    * The MQTT subscriber is working in QOS 1

-----------------------
<a name="historicingestion"/>

## historicingestion.py
### Data Ingestion: MQTT Subscriber and SQL inserter

This scripts takes care of the actual ingestion of data and inserts the data into the SQL table "priceshistory".
For more details about the actual SQL queries, consult the class PricesSQL of database.py 
Core features:
* Subscribes to the specific topic of each crypto
* Loads data into the SQL efficiently
Other functionalities:
* Can read the MQTT messages without inserting data into the SQL. Can be useful if you are planning to use the API data for other purposes.
* Filters input data: data that is not properly formatted or that is already present in the pricehistory table will not be considered.
* The MQTT subscriber is working in QOS 1
* The MQTT subscriber is able to read different topics, this is because a customized topic is made by the publisher for each crypto.

-------------------------------------------------------------------
<a name="database"/>

## database.py 
### Database Management Utilities for Cryptocurrency Predictor

This module contains the utility class used in order to interact with the SQL database instance. This stores: 
* Table priceshistory: historic price data for set of cryptos. Interface for this table is provided by UsersSQL class.
* Table users: user's chat states and preferences Interface for this table is provided by PricesSQL class.
This module also contains a wrapper class to manage prices predictions data stored in a local json file (class Predictions)

-------------------------------------------------------------------
<a name="apihistoricprices"/>

## apihistoricprices.py
### CoinGecko API price history Scraper and MQTT Publisher

This script scrapes the data of the CoinGecko API and publishes that data to the correct MQTT topic. The data includes the price history of each selected crypto.
Core features:
* Scrapes the price history for any number of cryptos and any number of days
* Publishes the crypto data into a customized MQTT topic called scraper/<name of the crypto>
* Messages are sent in QOS 1

-------------------------------------------------------------------
<a name="apicurrentpercentages"/>

## apicurrentpercentages.py
### CoinGecko API Current Price Scraper and MQTT Publisher

This scripts scrapes the current price data from the CoinGecko API, compares it to the price of the day before, calculates the percentage change for each given coin and publishes the percentage change in an MQTT topic.
The data includes the current price of each crypto the user is interested in.
Core features:
* Scrapes the current price of each crypto in the users table.
* Compares it to the day before price and calculates the percentage change
* The percentage change of all coins is sent by a dictionary data structure
* Publishes the crypto data into a customized MQTT topic called percentagechange
* The day before prices are saved in a json and updated daily by historicingestion.py
* Messages are sent in QOS 1


-------------------------------------------------------------------
<a name="firstscraping"/>

## first-history-scraping.py
### First price history scraper to populate the SQL

This script relies on apihistoricprices.py and it is advisable to refer to that script to enhance the code.
This script should be run before (or together with) historicingestion.py to load the scraped data in the SQL.

Core features:
* Extract the last 400 days for each supported crypto. This only done to first populate the SQL to ensure
the functioning of the prediction.
* The prediction needs 320 data points at minimum to operate.
* It is suggested to not overly increase the number of days that are being scraped because the coingecko API does
not support complete history of many of the less used coins. Moreover, take into consideration that the ingestion of more than 1k days of data per coin might result in long execution time.
