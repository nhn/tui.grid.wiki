## 1.1.0
(2015.11.03)
### Changed
- Changed namespace from `ne` to `tui`
- Separated **Meta-Column** (`_button`, `_number`) from **Data-Column** (normal column)
- Column-indexes now excludes Meta-columns and includes only Data-columns
- Replaced `columnFixIndex` option with `columnFixCount`
- Replaced `setColumnFixIndex()` method with `setColumnFixCount()`
- Excel-Download buttons in the toolbar area will be hidden if there's no matching API registered in the `Net` Addon.

### New
- Added `showColumn()` and `hideColumn()` method

### Fixed
- Unexpected change of ScrollTop in IE7 (recurrence)
- Mouse-wheel doesn't work on the scrollbar area
- Scrollbar doesn't work in IE11 for Windows 10
- `addRowClassName()`, `removeRowClassName()` doesn't work
- Incorrect layout with Bootstrap css
- Unable to move a cursor by clicking the point in the `input` element when using `singleClickEdit` option

## 1.0.4
(2015.10.01)
### Changed
- Applied gulp and browserify
- Applied CSS-preprocessor (stylus)
- Combined and refined image files
- Activated `Excel download` buttons
- `addon/net` can be created without form element
- Add new lines when pasting data at the end
- Refined protocol to sync data with server 

### New
- Added `singleClickEdit` option 
- Added `emptyMessage` option
- Added `setPerPage()` method to `addon/net` module

### Fixed
- Rendering error in IE compatibility mode
- Unexpected change of ScrollTop in IE7
- `removeCellClassName()` doesn't work
- `removeRow()` with `keepRowSpanData` option error
- `Tab` key removes the current input data


## 1.0.3
(2015.08.27)
### Changed
- Improved resizing method
- Focus on the input element automatically when inputting characters on the parent cell

### New
- Added `setSize()` method
- Added `inputEvents` option to `columnModelList.editOption`
- Added `dblclickCell` event to `on()` method
- Added `readyForKeyControl()` method
- Added callback function as a second parameter to `setRowList()` method

### Fixed
- Reduced width when using `fixedColumnIndex`
- Duplicate value on `getModifiedRowList()`
- `setValue()` Doesn't work correctly somtimes
- Error when pressing the key with no focused cell
- Position of the selection layer 1px lower than expected
- `onChange` event not triggered when pressing 'Enter' key on IE
- Unable to click an select box on IE
- Distorted layout when making a selection on IE
- The height of focused row expands on IE
- Double click event not triggered sometimes on IE7, IE8


## 1.0.2
(2015.07.30)

### Changed
- Improved smart rendering preformance

### New
- Added `converter` to `columnModelList.editOption`  
- Added `beforeContent`, `afterContent` to `columnModelList.editOption`
- Added `isFixedWidth` to `columnModelList` option
- Added `appendRow()` method
- Added `removeRow()` method
- Added `selectRow` event to `on()` method
- Added `refreshLayout()` method
- Added `setDisplayRowCount()` method
- Added `getIndexOfRow()` method

### Fixed
- Duplicate `rowKey` when appending row after removing
- No data in the handler function of `on()` method
- Throws error when removing rows that have a rowSpan data
- Scrolls to top when finishing edit mode of the `text-convertible` cell


## 1.0.1 
(2015.06.25)
### New
- Added `clickCell`, `mouseoverCell`, `mouseoutCell` events to `on()` method
- Added a `removeCheckedRow()` method
- Added `isSortable`, `useClientSort` options when creating a new instance
- Added `sortColumn`, `sortAscending` parameters to server reqeust

### Fixed
- Distorted layout on IE7
- Unable to select the texts in the input element on IE
- Infinite loop in the `changeAfterCallback`
- Duplicate call `changeAfterCallback`
- Unable to click an input element of the `text-convertible` cell.
- Clipping text when using `afterText` option


## 1.0.0
(2015.05.29)
- First Official Release