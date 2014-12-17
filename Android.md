# Android #

## Intro ##

The android application supports all devices that have at least Ice Cream Sandwich 4.0 sdk 14 on it.
We support phones, small tablets and tablets.

Features:

* Schedule overview
* Ability to favorite talks
    * You can get an overview in My Schedule
    * You get notified 10 minutes before start
* An indoor map to find the right rooms
* News

## Structure ##

* data: All the data communication to the api, local sqlite and content provider
* model: The data models that represent the data in the api, we use these models with GSON, a json parsing library
* ui: All activities, fragments and custom views
* utils: Utility and helper classes

## Tests ##

* ApiTest: This tests the online api. GET and POST actions are tested, though not extensively
* CalendarTest: This tests the calendar integration feature
* DbTest: This tests the local SQLite database, only inserts are tested
* ProviderTest: This tests the Content Provider, bulk delete, types and inserts are tested.
* SyncTest: This test executes the same code that the SyncProvider executes

