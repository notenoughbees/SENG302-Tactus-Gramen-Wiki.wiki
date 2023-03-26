UML classes of the SearchService and SearchObject that are used to search and filter Entities:

#### ![Blank_diagram\_-\_Page_2](uploads/36715841ae9d7ee96c82a4f03f31041c/Blank_diagram\_-\_Page_2.png)**SearchService**

The SearchService will be the service the controllers use to create paginated pages to display to the user. The service can also be used to do searches on an entity.

**Methods**:

* **search(SearchObject, Class<Entity>): List<Entity>** - Runs a search on the database given a SearchObject and the class of the Entity wanting to be searched. This method will return the search results as a List of the Entity objects. E.g. search(SearchObject, User.class) will return a list of User objects.
* **getPage(Pageable, List<Entity>): Page<Entity>** - Takes in a Pageable object containing current page and page size information and a List of Entities to be displayed. Returns a new Page object with the correct sublist to display to the user.
* **getPageFromSearch(Pageable, SearchObject, Class<Entity>): Page<Entity>** - Combines the first two methods and returns a Page object given a SearchObject and the EntityClass.

#### **SearchObject**

The SearchObject contains all the information we want to search for and filter by.

**Attributes:**

* **searchTerm** - Search string we'd like to match the main attribute in an entity with. E.g. "name" column in the Team entity.
* **filters** - A mapping containing all the column names of an entity we'd like to put filters on mapped to a List<String> of values to match that column name. E.g. { 'city' : \["Christchurch", "Auckland"\] } will filter the results to show entities that have a "city" value of "Christchurch" OR "Auckland".

**Methods**:

* **addSport(String)** - adds a sport to the sport filters.
* **removeSport(String)** - removes a sport from the sport filters if it exists.
* **addCity(String)** - adds a city to the city filters.
* **removeCity(String)** - removes a city from the city filters if it exists.

Updated (26/03/2023) - Sprint 2