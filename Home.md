# API Documentation

**svySearch** is an object-oriented API for parsing user input and applying searches against the data model.

## Creating a search object

The module consists of one scope, **svySimpleSearch** which contains the methods need to create and execute searches.

### createSimpleSearch
* *param* {String|JSFoundSet|JSRecord} *dataSource* The data source used
* *returns* [SimpleSearch](#simplesearch)
```
scopes.svySearch.createSimpleSearch(foundset);
scopes.svySearch.createSimpleSearch(record);
scopes.svySearch.createSimpleSearch('db:/example_data/orders');
```

## SimpleSearch

# Method Summary
Return Type | Method | Description
----------- | ------ | -----------
SearchProvider | [**addSearchProvider**](#addSearchProvider) | Adds a dataprovider to the search object.
JSDataSet | getDataSet | Executes the search and returns the results as a JSDataSet
String | getDataSource | Returns the data source used by the search object
String | getDateFormat | Returns the date format which is used to parse user input for searching dates
JSFoundSet | getFoundSet | Creates a factory foundset, runs the search and returns it
QBSelect | getQuery | Creates and returns a query object parsed from the user input
SearchProvider | getSearchProvider | Gets a SearchProvider by specified name (alias)
String | getSearchText | Gets the raw, unparsed input text
Boolean | loadRecords | Loads records on the specified foundset.
SimpleSearch | setDateFormat | Sets the date formatting which will be used to parse user input
SimpleSearch | setSearchAllColumns | Sets that all columns are to be searchable
SimpleSearch | setSearchText | Set the raw, user input to be parsed

## SearchProvider
### addSubstitution
### getAlias
### getDataProviderID
### getJSTable
### getSubstitutions
### isCaseSensitive
### isImpliedSearch
### setAlias
### setCaseSensitive
### setImpliedSearch 
