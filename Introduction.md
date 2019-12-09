# Abstract
Digital privacy is a multifaceted, complex problem. New laws, such as the [GDPR](https://ec.europa.eu/info/law/law-topic/data-protection/data-protection-eu_en) and [CCPA](https://oag.ca.gov/privacy/ccpa), attempt to solve some of those problems by giving new personal data rights to consumers. These new rights remain widely underutilized, and many consumers are still completely unaware of their existence. The goal of this project is to educate consumers about their personal data rights, specifically their right to access. This project incentivises users to practice their right of access by also providing an **offline** analysis of their personal information. Ultimately DataForMe aims to enable the average digital consumer to have more control over his personal information.

# The Problem

Digital privacy has been a concern for users since the web was created. In order for online companies to improve their services and user experience, they need to acquire personal data. Mishandling and misuse of such data, such as security leaks and outright sales of data, are just the surface of the digital privacy problem space. In 2019, data privacy laws such as the GDPR and CCPA are emerging. These give consumers new rights such as **access to**, **deletion of**, and **control over the sharing** of personal information. The existence of such laws opens new channels for consumers to interact with their personal information.

These laws were anticipated and needed for a long time. Their implementation is a step in the right direction, however a lot of problems remain.

The majority of users remain unaware of their rights to access. A survey conducted in Denmark concerning the GDPR with a sample size of 27,524 people yielded the following results:


![statista right of access survey](images/introduction/statista-survey.png)


The majority of users fall into the category of *never heard of it*, or *never exercised their right*. These numbers would be even more concerning in countries outside of the European Union.

The data presented to users is also often incomplete, erroneous, and lacks any sort of documentation.

An example of incompleteness is Spotify. Until recently they would only present their user with the last 3 months of data. During the making of this project they increased that amount to a year, however that is still not everything they have. Their most recent *Spotify Rewind Report* includes data from more than a year back.

An example of erroneous data would be some of the Facebook messages data. Some of the call durations presented span more than a few days. This wiki aims to record problems with the data as well. Visit [Data Problems](data-problems) page to see the current list. 


# About this Project

DataForMe is an attempt to create a framework for easier visualization of personal data. The goal is to give the average user more control, and insight into the data that various web services have on him/her.

This project is open-sourced under the [GPLv3](https://github.com/shukerov/dataforme/blob/master/LICENSE) license.

The website is designed to work client-side. All of the analysis happens locally in the user's browser. This way the user is left in control of his own information.

The project aims to use as few dependencies as possible. As such it is built with `vanilla js` and bundled with `webpack`.



