RocketCRUD handles the entire CRUD sequence and has a vast array of properties and customizations available.

# Basic usage

## For a table based CRUD

```javascript
 <rocket-crud url="{{ route('rocketcrudtable.basic') }}" title="Employees">
  </rocket-crud>
```

## For a list based CRUD

```javascript
  <rocket-crud url="{{ route('rocketcrudtable.basic') }}"
               title="Employees"
               display-type="list"
               title-field="name"
               sub-title-field="company"
               action-field="created_at"
  >

  </rocket-crud>
```

To understand list specific properties such as `title-field`, `sub-title-field` and `action-field`, please see `RocketList` docs.

# Own properties
```javascript
            url : {
              required : true,
              type : String //RocketDataLaravel route
            },
            id : String, //The ID used for external refreshes (see rocket table docs)
            title : String, 
           displayType : {
                type : String,
                default : 'table' //table or list
            },
            canEdit : {
                type : Boolean,
                default : true
            },
            canView : {
                type : Boolean,
                default : true
            },
            canAdd : {
                type : Boolean,
                default : true
            },
            canDelete : {
                type : Boolean,
                default : true
            },
```

# Property passed to sub-components
You may specify many properties that will be passed to RocketForm, RocketView, RocketTable and RocketList. For more information on these, please see the respective documentation of each component.

```javascript
            displayModifiers : Object, //Value modifiers passed to RocketTable or RocketList
            displayFilters : Object, //Filters passed to RocketTable or RocketList
            createModifiers : Object, //RocketForm modifiers passed to create
            editModifiers : Object, //RocketForm modifiers passed to edit
            viewModifiers : Object, //RocketForm modifiers passed to view
            createSlots : Array, //Slots passed to RocketForm during create
            editSlots : Array, //Slots passed to RocketForm during edit
            viewSlots : Array,//Slots passed to RocketForm during view
```




