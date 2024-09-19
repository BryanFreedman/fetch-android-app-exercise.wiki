
### FILTERING BY LISTID:

* Selection made using a spinner
* Options are stored as strings to accommodate “All List ID’s” option.
* Defaults to show all items, and recycler displays allItems
* If selection is made, “else” block calls filterItemsByListId (first converts string to integer) to filter the items based on the selected listId



### SORTING:
* Solution 1:
* * Using lexi comparator failed to recognize that (example Item 280 was higher than Item 29)
* Solution 2: 
* * Trims “Item “ from string and compares integers, but does not account for alternate names like “Product”
* Solution 3: 
* * Two directions: either prioritize the number, or prioritize the prefix? I choose to prioritize the number so that Product 1 precedes Item 2, even though “I” comes before “P”. 
* * Ensures robustness against formatting changes or misspelling. Though could I not have used the ID number? Perhaps there is an internal importance to sorting by the Item Name rather than the corresponding ID. 	
* * Use string builder to read the text, determine if the text is a number, add to string, and stop once a non-number character or the end is reached. The compare the emergent numbers

<br>**Solution 4 FINAL: Prioritize lexical sorting in case plain language items are used like “shampoo” or “coffee”**
* Extract letters and compare, then extract numbers and compare. This allows for Shampoo 31 and Shampoo 300 to be sorted, as well as ensuring they both come before TV 1. 
* ISSUE: what if an item begins with a number? For example 123 shampoo? 
* * Resolution: I will prioritize item alphabeticals over numbers, 123 shampoo will come after shampoo 1. This will ensure better grouping in a consumer exploration setting. 





### SEARCH:
Solution 1: Search by ID
* Does not account for implied use of customer searching for product
Solution 2: Search by both name and ID
* Search Bar Initialization:
* The searchEditText is initialized in the onCreate method. It listens for user input with the TextWatcher, monitoring changes in the EditText (search bar).
* TextWatcher:
* * The TextWatcher interface provides three methods:
* * beforeTextChanged: Runs before the text in the search bar changes. Empty so it doesn’t call anything 
* * onTextChanged: Is triggered whenever the text changes in the search bar. This is where the search and filtering happen.
* * afterTextChanged: Runs after the text has been changed. Empty.

<br> **Filter Logic in onTextChanged:**
1.  When user types into the search bar, the filterItems is called
1. Filter Items by Name or ID: 
1.  Inside filterItems, it checks if the query matches either the name or ID of an item
1.  If search bar is empty (no input), the entire list of items (allItems) is shown. Default behavior.
1. “allItems” list is iterated over and for each item, it checks if the name or id matches the user's query using toLowerCase to ensure case insensitivity
1.  “stringValueOf” converts the item's id into a string and checks if the search query matches part of the id
1. If the item matches the search query (either name or id), it is added to filteredList.
1.  Update RecyclerView: 
1.  After filtering the items based on search query, updateRecyclerView(filteredList) is called to update the RecyclerView in real time as the user types
