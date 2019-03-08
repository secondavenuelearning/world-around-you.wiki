# World Around You wiki (lite)
## Filter
### Overview
The Filter feature was designed to take input data from a database, as a js object, and return a culled and sorted version of the input. This returned data is dependent on the designed filters and sorting generated in the filters bar. By fault the filters bar has a filter for written language, and sign language, as well as a sorting filter.
### Details
**FiltersBar(id)**

Creates filter html and attaches them to the given id. After html has been the filter functionality is hooked up based on the filters generated. The functionality extends to toggling showing filter options, filtering data, and sorting data. 


**BuildMultiSelectFilter(filterID, filterName, filterOptions, filterTarget, icon)**
* (filterID: tag to be used for divs id)
* (filterName: text on the filter dropdown button, also for checkbox name)
* (filterOptions: array of strings that define the values and text for each checkbox int he filter)  

Given the input it generates a filter js object to be referenced when filtering data, and returns the filters html. 

Filter Structure: 
`
    {
        Data: [],
        ID: filterID,
        Name: filterName,
        Regex: "",
        FilterAgainst: filterTarget,
        Type: "Multi"   
    }
`


**UpdateMultiSelectFilter(filterData, target**)
* (filterData: property of filter in filters object to update)
* (target: html checkbox being clicked)

Updates a multiselect filter object's Regular Expression string to reflect the changes made to its html counterpart, once update has been made database is filtered using these updated parameters. 

**Filter(input)**
* (input: data source to be filtered)

Culls results that dont match filter parameters, if a filter has no options enabled then nothing is culled by this filter. If any data point being searched is an array then it will check against the arrays children individually. After filtering, the Sort() function is called, in order to sort the newly filtered data. Returns filtered data set.

**BuildSelectFilter(filterID, filterName, filterOptions, icon)**
* (filterID: tag to be used for divs id)
* (filterName: text on the filter dropdown button)
* (filterOptions: array of strings that define the values and text for each select option)

Given the input it generates a sorting filter js object, which will sort all data alphabetically/numerically by a field defined on this filter. It also returns the sorting filter html

Filter Structure:
` {
        Data: filterOptions,
        ID: filterID,
        Name: filterName,
        Regex: "",
        FilterAgainst: filterOptions[0],
        Type: "Single"
    }`

**UpdateSort(filterKey, target)**
* (filterKey: parameter name in filters object to update)
* (target: select dropdown to get new sorting field from)

Updates sorting filter to use new sorting filed value (like by author or title), given by its html counterpart. Once this has been updated this function calls the Sort function, in order to sort the data under this new field. 

**Sort(input, filterKey)**
* (input: data source to sort)
* (filterKey: parameter name of sorting filter in filters to sort by)

Organizes input in alphabetical/date order by sorting filter (like by title, author) and returns sorted version.

**ToggleOptionsVisible(target)**
* (target: filter html object that hold options div within)

Toggles filters options to be visible(display block, or none) of given target filter

**function GetValues(type, sourcedb)**
* (type: js object field name to select data from)
* (sourcedb: array of objects to look through)

Gets unique values from database source, used for filling filter options

