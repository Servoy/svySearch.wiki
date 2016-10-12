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

## Method Summary
Return Type | Method | Description
----------- | ------ | -----------
SearchProvider | [**addSearchProvider**](#addsearchprovider) | Adds a dataprovider to the search object.
Array\<SearchProvider\> | getAllSearchProviders | Get all search providers for this search object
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

## Method Details
## addSearchProvider
Adds a search provider to the search object. 

**Params**  

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
String | **dataProviderID** | The data provider that will be searched. Can be columns, related columns | **Required**
String | **alias** | The natural language name of the search provider. Used in explicit searches. | Optional. Default is same as data provider
Boolean | **impliedSearch** | Set this false to indicate that a provider is not searchable unless explicitly referenced | Optional. Default is True
Boolean | **caseSensitive** | Set this to be true to force case-sensitive search on this search provider | Optional. Default is False

**Returns** 
    SearchProvider

### getAllSearchProviders
Get all search providers for this search object

**Returns** 
    Array\<SearchProvider\>

### getDataSet 
Executes the search and returns the results as a JSDataSet

**Params**  

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
Number | **maxRows** | The max rows to retrieve | Optional. Default is -1 (unlimited)

**Returns** 
    JSDataSet

### getDataSource 
Returns the data source used by the search object

**Returns** 
    String
	
### getDateFormat 
Returns the date format which is used to parse user input for searching dates

**Returns** 
    String
	
	

# SearchProvider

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
