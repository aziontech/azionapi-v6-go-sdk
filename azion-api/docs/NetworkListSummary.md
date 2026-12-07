# NetworkListSummary

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **int64** |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Type** | Pointer to **string** | * &#x60;asn&#x60; - ASN * &#x60;countries&#x60; - Countries * &#x60;ip_cidr&#x60; - IP/CIDR | [optional] 
**LastEditor** | Pointer to **string** |  | [optional] 
**LastModified** | Pointer to **time.Time** |  | [optional] 
**CreatedAt** | Pointer to **time.Time** |  | [optional] 
**AcquiredVersion** | Pointer to **NullableString** | Tag or version the account acquired in the marketplace; null when it did not acquire the resource. | [optional] 
**Vendor** | Pointer to **NullableString** |  | [optional] 
**VersionId** | Pointer to **NullableString** | ID of the version metadata (use in /versions/{id} URLs) | [optional] 
**VersionState** | Pointer to **NullableString** | Build state of this version (queued, building, ready, error, ...) | [optional] 

## Methods

### NewNetworkListSummary

`func NewNetworkListSummary() *NetworkListSummary`

NewNetworkListSummary instantiates a new NetworkListSummary object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNetworkListSummaryWithDefaults

`func NewNetworkListSummaryWithDefaults() *NetworkListSummary`

NewNetworkListSummaryWithDefaults instantiates a new NetworkListSummary object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *NetworkListSummary) GetId() int64`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *NetworkListSummary) GetIdOk() (*int64, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *NetworkListSummary) SetId(v int64)`

SetId sets Id field to given value.

### HasId

`func (o *NetworkListSummary) HasId() bool`

HasId returns a boolean if a field has been set.

### GetName

`func (o *NetworkListSummary) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *NetworkListSummary) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *NetworkListSummary) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *NetworkListSummary) HasName() bool`

HasName returns a boolean if a field has been set.

### GetType

`func (o *NetworkListSummary) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *NetworkListSummary) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *NetworkListSummary) SetType(v string)`

SetType sets Type field to given value.

### HasType

`func (o *NetworkListSummary) HasType() bool`

HasType returns a boolean if a field has been set.

### GetLastEditor

`func (o *NetworkListSummary) GetLastEditor() string`

GetLastEditor returns the LastEditor field if non-nil, zero value otherwise.

### GetLastEditorOk

`func (o *NetworkListSummary) GetLastEditorOk() (*string, bool)`

GetLastEditorOk returns a tuple with the LastEditor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastEditor

`func (o *NetworkListSummary) SetLastEditor(v string)`

SetLastEditor sets LastEditor field to given value.

### HasLastEditor

`func (o *NetworkListSummary) HasLastEditor() bool`

HasLastEditor returns a boolean if a field has been set.

### GetLastModified

`func (o *NetworkListSummary) GetLastModified() time.Time`

GetLastModified returns the LastModified field if non-nil, zero value otherwise.

### GetLastModifiedOk

`func (o *NetworkListSummary) GetLastModifiedOk() (*time.Time, bool)`

GetLastModifiedOk returns a tuple with the LastModified field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastModified

`func (o *NetworkListSummary) SetLastModified(v time.Time)`

SetLastModified sets LastModified field to given value.

### HasLastModified

`func (o *NetworkListSummary) HasLastModified() bool`

HasLastModified returns a boolean if a field has been set.

### GetCreatedAt

`func (o *NetworkListSummary) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *NetworkListSummary) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *NetworkListSummary) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *NetworkListSummary) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetAcquiredVersion

`func (o *NetworkListSummary) GetAcquiredVersion() string`

GetAcquiredVersion returns the AcquiredVersion field if non-nil, zero value otherwise.

### GetAcquiredVersionOk

`func (o *NetworkListSummary) GetAcquiredVersionOk() (*string, bool)`

GetAcquiredVersionOk returns a tuple with the AcquiredVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcquiredVersion

`func (o *NetworkListSummary) SetAcquiredVersion(v string)`

SetAcquiredVersion sets AcquiredVersion field to given value.

### HasAcquiredVersion

`func (o *NetworkListSummary) HasAcquiredVersion() bool`

HasAcquiredVersion returns a boolean if a field has been set.

### SetAcquiredVersionNil

`func (o *NetworkListSummary) SetAcquiredVersionNil(b bool)`

 SetAcquiredVersionNil sets the value for AcquiredVersion to be an explicit nil

### UnsetAcquiredVersion
`func (o *NetworkListSummary) UnsetAcquiredVersion()`

UnsetAcquiredVersion ensures that no value is present for AcquiredVersion, not even an explicit nil
### GetVendor

`func (o *NetworkListSummary) GetVendor() string`

GetVendor returns the Vendor field if non-nil, zero value otherwise.

### GetVendorOk

`func (o *NetworkListSummary) GetVendorOk() (*string, bool)`

GetVendorOk returns a tuple with the Vendor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendor

`func (o *NetworkListSummary) SetVendor(v string)`

SetVendor sets Vendor field to given value.

### HasVendor

`func (o *NetworkListSummary) HasVendor() bool`

HasVendor returns a boolean if a field has been set.

### SetVendorNil

`func (o *NetworkListSummary) SetVendorNil(b bool)`

 SetVendorNil sets the value for Vendor to be an explicit nil

### UnsetVendor
`func (o *NetworkListSummary) UnsetVendor()`

UnsetVendor ensures that no value is present for Vendor, not even an explicit nil
### GetVersionId

`func (o *NetworkListSummary) GetVersionId() string`

GetVersionId returns the VersionId field if non-nil, zero value otherwise.

### GetVersionIdOk

`func (o *NetworkListSummary) GetVersionIdOk() (*string, bool)`

GetVersionIdOk returns a tuple with the VersionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersionId

`func (o *NetworkListSummary) SetVersionId(v string)`

SetVersionId sets VersionId field to given value.

### HasVersionId

`func (o *NetworkListSummary) HasVersionId() bool`

HasVersionId returns a boolean if a field has been set.

### SetVersionIdNil

`func (o *NetworkListSummary) SetVersionIdNil(b bool)`

 SetVersionIdNil sets the value for VersionId to be an explicit nil

### UnsetVersionId
`func (o *NetworkListSummary) UnsetVersionId()`

UnsetVersionId ensures that no value is present for VersionId, not even an explicit nil
### GetVersionState

`func (o *NetworkListSummary) GetVersionState() string`

GetVersionState returns the VersionState field if non-nil, zero value otherwise.

### GetVersionStateOk

`func (o *NetworkListSummary) GetVersionStateOk() (*string, bool)`

GetVersionStateOk returns a tuple with the VersionState field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVersionState

`func (o *NetworkListSummary) SetVersionState(v string)`

SetVersionState sets VersionState field to given value.

### HasVersionState

`func (o *NetworkListSummary) HasVersionState() bool`

HasVersionState returns a boolean if a field has been set.

### SetVersionStateNil

`func (o *NetworkListSummary) SetVersionStateNil(b bool)`

 SetVersionStateNil sets the value for VersionState to be an explicit nil

### UnsetVersionState
`func (o *NetworkListSummary) UnsetVersionState()`

UnsetVersionState ensures that no value is present for VersionState, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


