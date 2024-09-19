### API Test:
**Postman**
* GET https://fetch-hiring.s3.amazonaws.com/hiring.json returns correct data format

### UNIT TESTS:

* SortingTest located at app/src/test/java/com/example/fetch_exercise/SortingTest.java

> Test Data:<br>
ID, listId, name <br>
`1, 1, "123 Shampoo"`<br>
`2, 2, "Apple"`<br>
`3, 3, "Banana 42"`<br>
`4, 3, "Banana 10"`<br>
`5, 2, "Carrot"`<br>
`6, 1, "123 Soap"`<br>
`7, 1, null  // Null name`<br>
`8, 2, ""    // Blank name`<br>

Expected:<br>
> `Name: 123 Shampoo, ID: 11, List ID: 1`<br>
> `Name: 123 Soap, ID: 61, List ID: 1`<br>
> `Name: Apple, ID: 22, List ID: 2`<br>
> `Name: Carrot, ID: 52, List ID: 2`<br>
> `Name: Banana 10, ID: 43, List ID: 3`<br>
> `Name: Banana 42, ID: 33, List ID: 3`<br>
