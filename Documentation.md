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

# SimpleSearch

## Method Summary
Return Type | Method | Description
----------- | ------ | -----------
SearchProvider | [**addSearchProvider**](#addsearchprovider) | Adds a dataprovider to the search object.
Array\<SearchProvider\> | [**getAllSearchProviders**](#getallsearchproviders) | Get all search providers for this search object
JSDataSet | [**getDataSet**](#getdataset) | Executes the search and returns the results as a JSDataSet
String | [**getDataSource**](#getdatasource) | Returns the data source used by the search object
String | [**getDateFormat**](#getdateformat) | Returns the date format which is used to parse user input for searching dates
JSFoundSet | [**getFoundSet**](#getfoundset) | Creates a factory foundset, runs the search and returns it
QBSelect | [**getQuery**](#getquery) | Creates and returns a query object parsed from the user input
SearchProvider | [**getSearchProvider**](#getsearchprovider) | Gets a SearchProvider by specified name (alias)
String | [**getSearchText**](#getsearchtext) | Gets the raw, unparsed input text
Boolean | [**loadRecords**](#loadrecords) | Loads records on the specified foundset.
SimpleSearch | [**setDateFormat**](#setdateformat) | Sets the date formatting which will be used to parse user input
SimpleSearch | [**setSearchAllColumns**](#setsearchallcolumns) | Sets that all columns are to be searchable
SimpleSearch | [**setSearchText**](#setsearchtext) | Set the raw, user input to be parsed

## Method Details

### addSearchProvider
---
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
---
Get all search providers for this search object

**Returns** 
    Array\<SearchProvider\>

### getDataSet 
---
Executes the search and returns the results as a JSDataSet

**Params**  

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
Number | **maxRows** | The max rows to retrieve | Optional. Default is -1 (unlimited)

**Returns** 
    JSDataSet

### getDataSource 
---
Returns the data source used by the search object

**Returns** 
    String
	
### getDateFormat 
---
Returns the date format which is used to parse user input for searching dates

**Returns** 
    String
	
### getFoundSet
---
Creates a factory foundset, runs the search and returns it

**Returns** 
    JSFoundSet
	
### getQuery
---
Creates and returns a query object parsed from the user input

**Returns** 
    QBSelect

### getSearchProvider
---
Gets the specified SearchProvider

**Params**  

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
String | **aliasOrDataProvider** | The name or alias of the data provider | Required

**Returns** 
    SearchProvider or null if named SearchProvider is not found

### getSearchText
---
Gets the raw, unparsed input text

**Returns** 
    String

### loadRecords
---
Loads records in the specified foundset

**Params**  

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
JSFoundSet | **foundSet** | The JSFoundSet object upon which to load records | Required	
	
**Returns** 
    Boolean True indicates query was successful, although may have loaded zero records	
	
### setDateFormat
---
Sets the date formatting which will be used to parse user input

**Params** 

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
String | **format** | The format to use for date searches | Required	

**Returns** 
    SimpleSearch Returns this SimpleSearch for convenience, method chaining

### setSearchAllColumns
---
Sets that all columns are to be searchable

This should be called **before** adding any additional, related search providers	
	
**Returns** 
    SimpleSearch Returns this SimpleSearch for convenience, method chaining
	
### setSearchText
---
Set the raw, user input to be parsed

**Params** 

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
String | **searchText** | The raw text to be parsed | Required		
	
**Returns** 
    SimpleSearch Returns this SimpleSearch for convenience, method chaining
	
	
# SearchProvider

## Method Summary
Return Type | Method | Description
----------- | ------ | -----------
SearchProvider | [**addSubstitution**](#addsubstitution) | Add a substitution kev-value pair to this search provider
String | [**getAlias**](#getAlias) | Gets the alias of this search provider.
String | [**getDataProviderID**](#getdataproviderid) | Gets the data provider ID
JSColumn | [**getJSColumn**](#getjscolumn) | Get the JSColumn object that corresponds to this search provider
JSTable | [**getJSTable**](#getjstable) | Get the JSTable object that corresponds to this search provider
Array\<String\> | [**getSubstitutionsKeys**](#getsubstitutionskeys) | Get all the keys for substitutions
String | [**getSubstitutionValue**](#getsubstitutionvalue) | Get the substitution value for a given key
Boolean | [**isCaseSensitive**](#iscasesensitive) | Indicates if this SearchProvider is case-sensitive
Boolean | [**isImpliedSearch**](#isimpliedsearch) | Indicates if this SearchProvider is an implied search
SearchProvider | [**setAlias**](#setalias) | Sets the natural language name for this SearchProvider
SearchProvider | [**setCaseSensitive**](#setcasesensitive) | Specifies if this SearchProvider will perform case-sensitive searches
SearchProvider | [**setImpliedSearch**](#setimpliedsearch) | Specifies if this search provider is included in implied search

## Method Details

### addSubstitution	
---
Add a substitution kev-value pair to this search provider

Substitutions provide replacement capability for user input.

A typical use case involves parsing a value list display value

**Params** 

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
String | **key** | A string to be replaced | Required	
String | **value** | The value to replace it with | Required
	
**Returns** 
    SearchProvider this SearchProvider for convenience, method chaining
	
### getAlias	
---
Gets the alias of this search provider.

**Returns** 
    String The alias, or null if none was specified

### getDataProviderID	
---
Gets the data provider ID

**Returns** 
    String The data provider which will be searched
	
### getJSColumn	
---
Get the JSColumn object that corresponds to this search provider

**Returns** 
    JSColumn


### getJSTable	
---
Get the JSTable object that corresponds to this search provider

**Returns** 
    JSTable

### getSubstitutionsKeys	
---
Get all the keys for substitutions

**Returns** 
    Array<String>

### getSubstitutionValue	
---
Get the substitution value for a given key

**Params**

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
String | **key** | The substitution key | Required	

**Returns** 
    String


### isCaseSensitive	
---
Indicates if this SearchProvider is case-sensitive

**Returns** 
    Boolean

### isImpliedSearch	
---
Indicates if this SearchProvider is an implied search

**Returns** 
    Boolean

### setAlias	
---
Sets the natural language name for this SearchProvider

The alias can be used in explicit searches

**Params**

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
String | **alias** | The alias | Required	

**Returns** 
    SearchProvider this SearchProvider for convenience, method chaining

### setCaseSensitive	
---
Specifies if this SearchProvider will perform case-sensitive searches

**Params**

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
Boolean | **caseSensitive** | The value for case-sensitive | Required	

**Returns** 
    SearchProvider this SearchProvider for convenience, method chaining

### setImpliedSearch	
---
Specifies if this search provider is included in implied search

A value of **true** indicates that the provider will always be searched

A value of **false** indicates that provider will ONLY be searched when used in explicit field matching

**Params**

| Type | Name | Summary | Required
| ---- | ---- | ------- | --------
Boolean | **impliedSearch** | The value for implied search | Required	

**Returns** 
    SearchProvider this SearchProvider for convenience, method chaining
