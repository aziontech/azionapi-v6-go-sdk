# Acquisition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | Acquisition id | [optional] 
**ItemId** | Pointer to **string** | Item the account acquired | [optional] 
**Tag** | **NullableString** | Tag the account follows; null when it acquired a single version | 
**Version** | **string** | The version acquired, or where the tag pointed when it was acquired | 
**AcquiredAt** | Pointer to **string** | When it was acquired (ISO-8601) | [optional] 

## Methods

### NewAcquisition

`func NewAcquisition(tag NullableString, version string, ) *Acquisition`

NewAcquisition instantiates a new Acquisition object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAcquisitionWithDefaults

`func NewAcquisitionWithDefaults() *Acquisition`

NewAcquisitionWithDefaults instantiates a new Acquisition object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *Acquisition) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *Acquisition) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *Acquisition) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *Acquisition) HasId() bool`

HasId returns a boolean if a field has been set.

### GetItemId

`func (o *Acquisition) GetItemId() string`

GetItemId returns the ItemId field if non-nil, zero value otherwise.

### GetItemIdOk

`func (o *Acquisition) GetItemIdOk() (*string, bool)`

GetItemIdOk returns a tuple with the ItemId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItemId

`func (o *Acquisition) SetItemId(v string)`

SetItemId sets ItemId field to given value.

### HasItemId

`func (o *Acquisition) HasItemId() bool`

HasItemId returns a boolean if a field has been set.

### GetTag

`func (o *Acquisition) GetTag() string`

GetTag returns the Tag field if non-nil, zero value otherwise.

### GetTagOk

`func (o *Acquisition) GetTagOk() (*string, bool)`

GetTagOk returns a tuple with the Tag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTag

`func (o *Acquisition) SetTag(v string)`

SetTag sets Tag field to given value.


### SetTagNil

`func (o *Acquisition) SetTagNil(b bool)`

 SetTagNil sets the value for Tag to be an explicit nil

### UnsetTag
`func (o *Acquisition) UnsetTag()`

UnsetTag ensures that no value is present for Tag, not even an explicit nil
### GetVersion

`func (o *Acquisition) GetVersion() string`

GetVersion returns the Version field if non-nil, zero value otherwise.

### GetVersionOk

`func (o *Acquisition) GetVersionOk() (*string, bool)`

GetVersionOk returns a tuple with the Version field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersion

`func (o *Acquisition) SetVersion(v string)`

SetVersion sets Version field to given value.


### GetAcquiredAt

`func (o *Acquisition) GetAcquiredAt() string`

GetAcquiredAt returns the AcquiredAt field if non-nil, zero value otherwise.

### GetAcquiredAtOk

`func (o *Acquisition) GetAcquiredAtOk() (*string, bool)`

GetAcquiredAtOk returns a tuple with the AcquiredAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcquiredAt

`func (o *Acquisition) SetAcquiredAt(v string)`

SetAcquiredAt sets AcquiredAt field to given value.

### HasAcquiredAt

`func (o *Acquisition) HasAcquiredAt() bool`

HasAcquiredAt returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


