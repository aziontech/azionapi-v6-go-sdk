# AcquireItemRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Tag** | Pointer to **string** | Acquire the whole item, following latest: every published version and every named tag  * &#x60;latest&#x60; - latest | [optional] 
**Version** | Pointer to **string** | Acquire this version only, which the account keeps | [optional] 

## Methods

### NewAcquireItemRequest

`func NewAcquireItemRequest() *AcquireItemRequest`

NewAcquireItemRequest instantiates a new AcquireItemRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAcquireItemRequestWithDefaults

`func NewAcquireItemRequestWithDefaults() *AcquireItemRequest`

NewAcquireItemRequestWithDefaults instantiates a new AcquireItemRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetTag

`func (o *AcquireItemRequest) GetTag() string`

GetTag returns the Tag field if non-nil, zero value otherwise.

### GetTagOk

`func (o *AcquireItemRequest) GetTagOk() (*string, bool)`

GetTagOk returns a tuple with the Tag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTag

`func (o *AcquireItemRequest) SetTag(v string)`

SetTag sets Tag field to given value.

### HasTag

`func (o *AcquireItemRequest) HasTag() bool`

HasTag returns a boolean if a field has been set.

### GetVersion

`func (o *AcquireItemRequest) GetVersion() string`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *AcquireItemRequest) GetVersionOk() (*string, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *AcquireItemRequest) SetVersion(v string)`

SetVersion sets Version field to given value.

### HasVersion

`func (o *AcquireItemRequest) HasVersion() bool`

HasVersion returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


