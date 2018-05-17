# Introduction
RocketTable is a datatable implementation.

It could be initiated as follows:

```php
  <rocket-data-table 
     title="My Data Table"
     url="{{ route('rocketdatatable.basic') }}"  
     :value-modifiers="modifiers" 
     :filters="filters"
     :main-menu="mainMenu"
     :row-menu="rowMenu"
     v-model="selected" :enable-selection="true"
     id="table1"
  >
        <v-icon slot="mainmenu">delete</v-icon>
        <v-btn color="primary" dark slot="pager-actions">Add 7 employees</v-btn>
  </rocket-data-table>
```
# Properties
## Main menu
The main menu is situated at the top of the table. You can specify items in the following format:

```javascript
[
 {
   label : 'Add...',
   icon : 'add',
   closure : function(state){
               this.currentState='add';
               this.lastDisplayState=JSON.parse(JSON.stringify(state));
              }.bind(this)
 },
 {} //separator
]
```
Separators can be created with empty objects in the array.

Depending on the `this` context you want, you need to be careful with fat arrow functions `()=>{}`. 

If you are specifying the menu directly in `data`, it will be difficult to bind your current context, instead defined `mainMenu` as an array, and push the items from mounted OR specify mainMenu in `computed`. You can then bind as in the example.

## Row menu
The row menu is situated with a ... menu to the right of each row.
```javascript
[
 {
   label : 'Edit...',
   icon : 'mode_edit',
   show : function(record,state){
                          //record is the entire record as displayed by the table 
                          //For info on state see below "Advanced Properties"
                return true;
           }.bind(this)
   closure : function(id,record,state){
                          //id is the value of the primary key. 
                          //record is the entire record as displayed by the table 
                          //For info on state see below "Advanced Properties"
                       }.bind(this)
 },
 {} //separator
]
```
The function binding applies similar to `main-menu` described above.

The show property is optional should be a closure returning a Boolean, whether the item should show or not.

## Value modifiers
Specify a closure with the name of the column that you want to modify. You can then modify and return the value.

```javascript
 modifiers : {
                email(value,record){
                    return '['+value+']';
                }
            },
```
## Filters
These filters refer to filters in the Vue sense (pipes in Angular). Filters are passed in an object. The object should contain the column name as key and all the filters in an array. Each filter could be an array of arguments. Argument 0 is the filter's name, Argument 1 to n is the filter arguments as in Vue.

```javascript
filters:{
     created_at : [['rdate','auto']]
  },
```

# External Refresh
To externally refresh the grid, you need to specify the `id` property. You may then call `this.$rocketData.refresh('id')` or `RocketEventHub.refresh('id');`

# Advanced properties

## Initial display state

`initialDisplayState` or `initial-display-state` is used to start RocketTable off where it ended previously in terms of sort, filter and pagination state. The `displaystate` is passed as the 3rd parameter in the `row-menu` closure. That object could be passed again in `initialDisplayState`. 

The state typically looks like this:

```javascript
const state={
 pageNumber : 1,
 pageSize: 10,
 orderBy: [{
                fieldId:'created_at',direction:'desc'
            }],
 filters: {},
};
```


