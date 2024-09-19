## Introduction

**Exercise Reference:** ​​https://fetch-hiring.s3.amazonaws.com/mobile.html

**User stories:**

* **MVP:**
* * User must be able to view the list of items stored at https://fetch-hiring.s3.amazonaws.com/hiring.json in a way that is easy to read
* * User must be able to see results grouped by “listId” and in order of “name”
* * User should not see items with blank or null “names”

* **Nice to haves:**
* * Follow Fetch design language (see STYLING doc)
* * List ID filtering
* * Search bar

**Build requirements:**
* Native Android App that supports current OS release 
* * (Android 15, API 35 - rel. 9/3/2024 VERY EARLY, focus on backwards compatibility - Android 7.0 Nougat, API 24 is supported on 97.4% of devices), run on API 35 Emulator
* Built with **Java** or Kotlin
* Internet connectivity for API GET call
* * Retrofit
* Sorting algorithm for grouping
* Filtering/search system 

**Basic data path:**
* API GET retrieves JSON
* JSON is parsed 
* Blank/null items are filtered out
* Sort by listId
* Sort by name
* Populate thumbnail cards in final order




