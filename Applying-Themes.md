Toast-UI Grid provides you an easy way to customize the style of the grid. With `applyTheme()` method, you can easily change entire styles of the grid. 

### Using Built-in Presets

There are three built-in presets in the Toast-UI Grid - **default**, **striped** and **clean**. To apply one of these presets, you only have to add one line of code to your source code:

```javascript
tui.Grid.applyTheme('default');
```

If you run the code above or don't apply any preset, the **default** preset will be applied. It looks like below.

![screen shot 2016-05-03 at 12 44 18 pm](https://cloud.githubusercontent.com/assets/12269489/14974221/0f47d544-112d-11e6-9281-182d58624c43.png)

Using the **striped** preset adds zebra-striping to the table. 
```javascript
tui.Grid.applyTheme('striped');
```
The result will looks like below. 

![screen shot 2016-05-03 at 12 44 44 pm](https://cloud.githubusercontent.com/assets/12269489/14974230/23ff3982-112d-11e6-9114-be78ea64faba.png)

If you want more clean and basic style, use the **clean** preset. 
```javascript
tui.Grid.applyTheme('clean');
```
It has a very simple design like below.

![screen shot 2016-05-03 at 12 45 28 pm](https://cloud.githubusercontent.com/assets/12269489/14974232/2a32fc3a-112d-11e6-9cc7-91adc192243c.png)








### Customizing themes

If you want to apply your own styles to the grid, you can extend the preset theme with your own options. The `applyTheme()` method has a second parameter, which extends the existing theme options. For example, if you want to use **clean** preset with only changing the text color to `#000`, you can write code like below.

```javascript
tui.Grid.applyTheme('clean', {
	grid: {
		text: '#000'
	}
});
```

The following example extends the **default** preset with the custom options. The options are the same with the **clean** preset. You can see the result by comparing the **default** and the **clean** preset in the screenshots above.

```javascript
tui.Grid.applyTheme('default',
    grid: {
        border: '#e0e0e0'
    },
    toolbar: {
        border: '#e0e0e0'
    },
    cell: {
        normal: {
            background: '#fff',
            border: '#e0e0e0',
            showVerticalBorder: false,
            showHorizontalBorder: true
        },
        head: {
            background: '#fff',
            border: '#e0e0e0'
        },
        selectedHead: {
            background: '#e0e0e0'
        }
    }
});
```


### Available custom options

The object in the following example has all available options to customize theme.

```javascript
{
    grid: {
        background: '#fff',
        border: '#ccc',
        text: '#444'
    },
    selection: {
        background: '#4daaf9',
        border: '#004082'
    },
    toolbar: {
        border: '#ccc',
        background: 'transparent'
    },
    scrollbar: {
        background: '#f5f5f5',
        thumb: '#d9d9d9',
        active: '#c1c1c1'
    },
    cell: {
        normal: {
            background: '#fbfbfb',
            border: '#e0e0e0',
            text: '#333'
            showVerticalBorder: true,
            showHorizontalBorder: true
        },
        head: {
            background: '#eee',
            border: '#ccc',
            text: '#333',
            showVerticalBorder: true,
            showHorizontalBorder: true
        },
        selectedHead: {
            background: '#d8d8d8',
            text: '#333'
        },
        focused: {
            background: '#d8d8d8',
            border: '#418ed4'
    	},
    	required: {
            background: '#fffdeb',
            text: '#333'
    	},
    	editable: {
            background: '#fff',
            text: '#333'
    	},
    	disabled: {
            background: '#fff',
            text: '#b0b0b0'
    	},
    	invalid: {
            background: '#ff8080',
            text: '#b0b0b0'
    	},
    	dummy: {
            background: '#fff'
    	},
        evenRow: {
            background: '#fff'
        },
        currentRow: {
            background: '#fff'
        }
    }
}
```
