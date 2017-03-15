Welcome to the xlg component wiki!

We will be presenting a few component which can be use to tackle some of the challenges faced by developer while developing a app via spring framework.

For a start, let's kick off with the Pagination component.

# Premise
In many of the application development, especially web or web services, projecting data piece-wise from a DB is almost a mandatory technical challenge that all developers will need to address. Under normal circumstances the developer are left alone to overcome it which result in some nasty code. The Pagination component depict here is tested against spring framework and with some tweak it should be able to work in other environment.


Pagination is about projecting data piece-wise so that we will not be extracting too much data from the db or other data store other than needed. Just imagine a use case to get all employees resulted in a 1 millions record being fetch from the db and stream via json to the web browser for the user to view. Any system encountering such a request will face difficulty attending to other request. 

# Problem Domain
To properly address the pagination problem we need to understand the problem the developer need to overcome. 

1. Propagating the page to fetch from the request. For a web based application, the page to fetch can be establish from the query parameter.
2. Propagating the page and no of records to the DAO layer, possibly introducing new api method to pass in the page and no of records.
3. Write the sql to retrieve the no of records required.

Extracting the page to fetch might not be difficult, a simple filter will do, it is the propagating the info to the DAO layer without the need to introduce api to accommodate the additional parameter is the key. Here we make use of the ThreadLocal to propagate the information across various application layering. Next, it is the task of writing the sql which is optimise for each DB it is working on.

# Pagination component
The Pagination component involves a few classes to elegantly address the problem it is solving.

1. Firstly, a filter which will inspect the query parameter to get the page to view. It can be configured to look at other query parameter beside the default parameter, page. The filter will setup a PagingConfig aasociated with the current thread via a ThreadLocal.
2. Secondly, a AOP aspect to be declare in the service facade layer or web layer to indicate which DAO api to inject the pagination behavior and configure the no of records to fetch, i.e. pageSize. This allow other parts of the application to access the same DAO api with or without the pagination.
3. Defined a delegate.datasource properties to take in the delegate data source name, i.e. the actually data source from dbcp or jndi. The, ProxyDataSource, will take in the delegate data source. All collaborator that reference data source must be wired with the ProxyDataSource.
4. Lastly, a properties db.type with values. i.e. either sqlserver or postgresql, to wired the appropriate IOverrideSql to override the sql before passing to the DB.

XML configuration is the technique used to wired up the dependencies. 

