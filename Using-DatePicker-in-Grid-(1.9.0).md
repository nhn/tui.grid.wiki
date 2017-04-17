The [Toast-UI Date-Picker](https://github.com/nhnent/tui.component.date-picker) component can be easily integrated into the Toast-UI Grid. Just by adding some options to the `columnModelList`, you can use a Date-Picker in the Grid without extra coding.

*(This feature has been added from version 1.3.0)*

## Including Component Files

Before using the Date-Picker, you need to include JS files into your page. As the Date-Picker component uses the Calendar component for its own dependency, you need two files - `date-picker.js` and `calendar.js`. If you downloaded the Grid through [Bower](http://bower.io), those files would be in the `bower_components` directory.

```html
<script src="bower_components/tui-component-calendar/calendar.js"></script>
<script src="bower_components/tui-component-date-picker/date-picker.js"></script>
```

You can also download those files manually. For more information, see 
Github repository of the [Calendar](https://github.com/nhnent/tui.component.calendar) and [Date-picker](https://github.com/nhnent/tui.component.date-picker).

## Adding options to the `columnModelList`

To use a Date-Picker, you need to add the `component` option to the `columnModelList`. This is all you need to do, since the Grid internally creates instances of `tui-component-calendar` and `tui-component-date-picker`, and controls them in response to user control. The option looks like below.

```javascript
[
    {
        title: 'c1',
        columnName: 'c1',
        editOption: {
            type: 'text',
        },
        component: {
            name: 'datePicker'
        }
    },
    {
        title: 'c2',
        columnName: 'c2',
        editOption: {
            type: 'text'
        },
        component: {
            name: 'datePicker',
            option: {
                dateForm: 'yyyy-mm-dd',
                selectableRanges: [
                    [{year: 2015, month: 5, date: 10}, {year: 2016, month: 7, date: 20}]
                ]
            }
        }
    }
]
```

Notice that the value of the `editOption.type` is `text`. The Date-Picker component will be activated only for the `text` type column. 

Let's see the each property of the `component` object.

### `component.name`

The `name` property indicates a name of the target component. You should set this value to `datePicker` for using a Date-Picker component.

### `component.option`

Using the `option` property, you can set up options to be used to create a Date-Picker instance. The available options are `date`, `dateForm` and `selectableRanges`. For more information, see the [Date-Picker API page](http://nhnent.github.io/tui.component.date-picker/latest). 

*(Although there are much more options available for the Date-Picker component, other options are restricted as they might cause some integration issues.)*

## Example Page

You can see the sample Grid using Date-Picker component [here](https://nhnent.github.io/tui.grid/1.9.0/tutorial-example5.html).
