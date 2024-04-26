## Business Questions Implemented

As it was not completeley implemented on the Sprint 2, we decided to fully implement the business questions for type 2 on this Sprint and the 3 other questions that we should answer, they are listed bellow.

| Question | Type | Visualization    | Explanation    | 
| :---:   |  :---: | :---:            | :---: | 
| What is the mean of clicks a person does to enroll as a tutor?  | 2   | Enroll as a tutor flow |  |
| Was my class added to my classes list after adding it? |      2    |         |         |
|was my application as tutor sended after applying as tutor?|      2    |         |         |
|Is there any tutor that has rating above 4.0 on the class I want? |      2    |         |         |
|  BQ<1>  |          |         |         |
|  BQ<2>  |          |         |         |
|  BQ<3>  |          |         |         |

## Eventual connectivity strategies 
We used a way to let the user know when they do not have internet connection and we separate ir in two ways, firstly we implemented an error that returns our firebase auth library, that way it will show a warning message like the one bellow:

<Fotito>

Also, there could be a problem if the user is already logged into the application, so we implemented another warnings in case the user lost their internet connection already logged into the app, it shows an error message as the one bellow:

<Fotito>

## Local Storage Strategies.

As there is some information we do not require to get to our DB, we thought we could save the information of the tutors a user decided to save to therir favoutites, so that way we are saving space in our DB's that does not give the organization that much of value because we already have the ratings of a user. Formaking this real we implemented a library that helps us to get access to the local storage of the device, it is called Share-Preferences, we know it is not a library that gives us encrypted or secure local storage and that the other apps we have on the device could access the information we store in there, but, as we are saving non-personal information there is no risky vulnerability in it. Furthermore, if we consider we could save more information, but, more sensitive information we could use Secure Storage, that gives us the opportunity of scape vulnerabilities for sensitive information.

<Fotito>

## Multi-Thrading Strategies.



## Caching strategy.

## All the features implemented.
