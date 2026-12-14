# SQLStatementResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Results** | Pointer to [**SQLResult**](SQLResult.md) | Result of the statement, when it succeeded. | [optional] 
**Error** | Pointer to **string** | Error message of the statement, when it failed. | [optional] 

## Methods

### NewSQLStatementResult

`func NewSQLStatementResult() *SQLStatementResult`

NewSQLStatementResult instantiates a new SQLStatementResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSQLStatementResultWithDefaults

`func NewSQLStatementResultWithDefaults() *SQLStatementResult`

NewSQLStatementResultWithDefaults instantiates a new SQLStatementResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetResults

`func (o *SQLStatementResult) GetResults() SQLResult`

GetResults returns the Results field if non-nil, zero value otherwise.

### GetResultsOk

`func (o *SQLStatementResult) GetResultsOk() (*SQLResult, bool)`

GetResultsOk returns a tuple with the Results field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResults

`func (o *SQLStatementResult) SetResults(v SQLResult)`

SetResults sets Results field to given value.

### HasResults

`func (o *SQLStatementResult) HasResults() bool`

HasResults returns a boolean if a field has been set.

### GetError

`func (o *SQLStatementResult) GetError() string`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *SQLStatementResult) GetErrorOk() (*string, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *SQLStatementResult) SetError(v string)`

SetError sets Error field to given value.

### HasError

`func (o *SQLStatementResult) HasError() bool`

HasError returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


