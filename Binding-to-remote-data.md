Binding to remote data

## Net add-on

In general, Toast-UI Grid is working on the front-end environment using local data. However, you can also bind remote data using  'Net' add-on. To use it, call `use` method like example below.

```javascript
grid.use('Net', {
    perPage: 100,
    api: {
        readData: 'api/readData'    
    }    
});
```

The `use` method receives an option object as a parameter, which has properties below.

- **perPage** `{number}` : Number of rows displayed in a page
- **api**
    - **readData** '{string}` : URL to which the request for fetching data is sent

There are also another properties available in this option, which you can find at the `module:addon/net` section of [the API page](http://nhnent.github.io/tui.grid/api/).

This is all thing to fetch data from the remote server. Then the `grid` instance sends the request to the URL, parses the response data, and displays them on the screen. The `readData` is a required property for using `Net` add-on, which is used when initializing the instance or when data needs to be refreshed by changing pages.

## Protocol of `readData`

Let's take a look at the protocol of `readData`. When the Grid sends the request to the specified URL, it uses 'GET' method and the parameter string will be like following.

```
page=1&perPage=10
```
- **page** `{number}` : Number of current page
- **perPage** `{number}` : Number of rows displayed in a page

If you are using the *sort* feature, the sort options should be added to the parameter string like this.

```
page=1&perPage=10&sortColumn=XXX&sortAscending=true
```

- **sortColumn** `{string}` : The name of the column which determines the order of rows
- **sortAscending** `{boolean}` : `true` if ascending, `false` if descending

The response data should be a JSON string. If the request processed successfully, the response data should be like this.

```json
{
    "result": true,
    "data": {
        "contents": [],
        "pagination": {
            "page": 1,
            "totalCount": 100
        }
    }
}
```

- **result** `{boolean}` : `true` if the request processed successfully, `false` if not
- **data**
    - **contents** `{array}` : An array of row data. Same value with the parameter of `grid.setRowList()` method.
    - **pagination**
        - **page** `{number}` : Number of current page
        - **totalCount** `{number} : Count of all rows

If an error occurred when processing request, `result` should be `false` and the `message` should be added.

```json
{
    "result": false,
    "message": "Error message from the server"
}
```

## Saving changed data

If you want save changed data to the remote server, you can use following APIs.

- **createData** : To send only newly added data
- **updateData** : To send only updated data
- **deleteData** : To send only deleted data
- **modifyData** : To send added/updated/deleted data at all

To use these APIs, you have to register the URL of each request in advance.

```javascript
grid.use('Net', {
    perPage: 100,
    api: {
        readData: '/api/readData',
        createData: '/api/createData',
        updateData: '/api/updateData',
        modifyData: '/api/modifyData',
        deleteData: '/api/deleteData'
    }
});
```

Then you can use the `request()` method to send each request like example below.
(This is just a simplified example. See [the API page](http://nhnent.github.io/tui.grid/api) for more detailed information.)

```javascript
var net = grid.getAddOn('Net');

net.request('createData'); // Send a request to '/api/createData'
net.request('updateData'); // Send a request to '/api/updateData'
```

If you call `request()` method, the Net sends the request with a changed data. The data is a JSON string of array which contains all data of changed row. For example, if you changed two rows in the data and called `request('updateData')`, sending data string will be like this.
```
updateList=[{"c1":"data1-1","c2":"data1-2,"rowKey":1},{"c1":"data2-1","c2":data2-2,"rowKey":2}]
```
(In real case, the data will be URL-Encoded)

Another APIs uses the same type of the data with a different parameter name. The `craeteDate` uses **createList**, and the `deleteData` uses **deleteList** as a name of parameter. In the case of `modifyData`, names of the parameter includes **createList**, **updateList**, **deleteList**.

The response data from the remote server, which is also a JSON string, should be like this.

```json
{
    "result": true,
    "data": {}
}
```

The `data` property is optional. You can use it if you want to send a data as a result from the remote server. If an error occurred, the `result` property should be `false`, and the `message` property is required to pass an error message to the client.

```json
{
    "result": false,
    "message": "Error message from the server"
}
```

## Using callback

You can register callback functions for each state of the process using `on()` method of a grid instance. List of available events is like below.

```javascript
grid.on('beforeRequest', function(data) {
    // before sending a request
}).on('response', function(data) {
    // when receiving response regardless of success/fail
}).on('successResponse', function(data) {
    // when the result is true
}).on('failResponse', function(data) {
    // when the result is false
}).on('errorResponse', function(data) {
    // when an error occurred
});
```

## Download-excel button

There are 'Download-excel' and 'Download-excel-all' buttons at the control panel which is at the bottom of the Grid. This buttons doesn't work unless the corresponding API exists in the Net.

```javascript
grid.use('Net', {
    perPage: 100,
    api: {
        readData: '/api/readData',
        downloadExcel: '/api/download/excel', // To download page data as an excel file
        downloadExcelAll: '/api/download/excelAll' // To download all data as an excel file
    }
});
```

Now, if you click the button and the server implements the feature, the browser will start to download the data as an excel file. The request protocol is same with protocol of `readData`. However, in the case of `downloadExcelAll` API, `page` and `perPage` parameter will be excluded.
