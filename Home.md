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

### addSearchProvider
* **param** {String} **dataProviderID**
* **param** {String} \[**alias**\]
* **param** {Boolean} \[**impliedSearch**\]
* **param** {Boolean} \[**caseSensitive**\]
* **returns** {SearchProvider}
### getDataSet
### getDataSource
### getDateFormat
### getFoundSet
### getQuery
### getSearchProvider
### getSearchText
### loadRecords
### setDateFormat
### setSearchAllColumns
### setSearchText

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
