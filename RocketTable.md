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
  >
  </rocket-data-table>
```

# Advanced properties

## Initial display state

`initialDisplayState` or `initial-display-state` is used to start RocketTable off where it ended previously in terms of sort, filter and pagination state. The `displaystate` is passed as the 3rd parameter in the `row-menu` closure. That object could be passed again in `initialDisplayState`.


