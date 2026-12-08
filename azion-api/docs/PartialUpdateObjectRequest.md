# PartialUpdateObjectRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ObjectKey** | **string** |  | 
**Overwrite** | Pointer to **bool** | Replace an object already at the new key. False when omitted. | [optional] 

## Methods

### NewPartialUpdateObjectRequest

`func NewPartialUpdateObjectRequest(objectKey string, ) *PartialUpdateObjectRequest`

NewPartialUpdateObjectRequest instantiates a new PartialUpdateObjectRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPartialUpdateObjectRequestWithDefaults

`func NewPartialUpdateObjectRequestWithDefaults() *PartialUpdateObjectRequest`

NewPartialUpdateObjectRequestWithDefaults instantiates a new PartialUpdateObjectRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetObjectKey

`func (o *PartialUpdateObjectRequest) GetObjectKey() string`

GetObjectKey returns the ObjectKey field if non-nil, zero value otherwise.

### GetObjectKeyOk

`func (o *PartialUpdateObjectRequest) GetObjectKeyOk() (*string, bool)`

GetObjectKeyOk returns a tuple with the ObjectKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetObjectKey

`func (o *PartialUpdateObjectRequest) SetObjectKey(v string)`

SetObjectKey sets ObjectKey field to given value.


### GetOverwrite

`func (o *PartialUpdateObjectRequest) GetOverwrite() bool`

GetOverwrite returns the Overwrite field if non-nil, zero value otherwise.

### GetOverwriteOk

`func (o *PartialUpdateObjectRequest) GetOverwriteOk() (*bool, bool)`

GetOverwriteOk returns a tuple with the Overwrite field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOverwrite

`func (o *PartialUpdateObjectRequest) SetOverwrite(v bool)`

SetOverwrite sets Overwrite field to given value.

### HasOverwrite

`func (o *PartialUpdateObjectRequest) HasOverwrite() bool`

HasOverwrite returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


