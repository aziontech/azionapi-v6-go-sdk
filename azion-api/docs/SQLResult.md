# SQLResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Columns** | **[]string** | Column names, in order. Empty for a statement that returns no rows. | 
**Rows** | **[][]interface{}** | One list of values per row, in column order. A value is an integer, a number, a string, null, or an object {\&quot;base64\&quot;: \&quot;...\&quot;} for a blob. | 
**RowsRead** | Pointer to **int64** | Rows the statement read. | [optional] 
**RowsWritten** | Pointer to **int64** | Rows the statement wrote. | [optional] 
**QueryDurationMs** | Pointer to **float64** | Time the statement took, in milliseconds. | [optional] 

## Methods

### NewSQLResult

`func NewSQLResult(columns []string, rows [][]interface{}, ) *SQLResult`

NewSQLResult instantiates a new SQLResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSQLResultWithDefaults

`func NewSQLResultWithDefaults() *SQLResult`

NewSQLResultWithDefaults instantiates a new SQLResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetColumns

`func (o *SQLResult) GetColumns() []string`

GetColumns returns the Columns field if non-nil, zero value otherwise.

### GetColumnsOk

`func (o *SQLResult) GetColumnsOk() (*[]string, bool)`

GetColumnsOk returns a tuple with the Columns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetColumns

`func (o *SQLResult) SetColumns(v []string)`

SetColumns sets Columns field to given value.


### GetRows

`func (o *SQLResult) GetRows() [][]interface{}`

GetRows returns the Rows field if non-nil, zero value otherwise.

### GetRowsOk

`func (o *SQLResult) GetRowsOk() (*[][]interface{}, bool)`

GetRowsOk returns a tuple with the Rows field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRows

`func (o *SQLResult) SetRows(v [][]interface{})`

SetRows sets Rows field to given value.


### GetRowsRead

`func (o *SQLResult) GetRowsRead() int64`

GetRowsRead returns the RowsRead field if non-nil, zero value otherwise.

### GetRowsReadOk

`func (o *SQLResult) GetRowsReadOk() (*int64, bool)`

GetRowsReadOk returns a tuple with the RowsRead field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRowsRead

`func (o *SQLResult) SetRowsRead(v int64)`

SetRowsRead sets RowsRead field to given value.

### HasRowsRead

`func (o *SQLResult) HasRowsRead() bool`

HasRowsRead returns a boolean if a field has been set.

### GetRowsWritten

`func (o *SQLResult) GetRowsWritten() int64`

GetRowsWritten returns the RowsWritten field if non-nil, zero value otherwise.

### GetRowsWrittenOk

`func (o *SQLResult) GetRowsWrittenOk() (*int64, bool)`

GetRowsWrittenOk returns a tuple with the RowsWritten field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRowsWritten

`func (o *SQLResult) SetRowsWritten(v int64)`

SetRowsWritten sets RowsWritten field to given value.

### HasRowsWritten

`func (o *SQLResult) HasRowsWritten() bool`

HasRowsWritten returns a boolean if a field has been set.

### GetQueryDurationMs

`func (o *SQLResult) GetQueryDurationMs() float64`

GetQueryDurationMs returns the QueryDurationMs field if non-nil, zero value otherwise.

### GetQueryDurationMsOk

`func (o *SQLResult) GetQueryDurationMsOk() (*float64, bool)`

GetQueryDurationMsOk returns a tuple with the QueryDurationMs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueryDurationMs

`func (o *SQLResult) SetQueryDurationMs(v float64)`

SetQueryDurationMs sets QueryDurationMs field to given value.

### HasQueryDurationMs

`func (o *SQLResult) HasQueryDurationMs() bool`

HasQueryDurationMs returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


