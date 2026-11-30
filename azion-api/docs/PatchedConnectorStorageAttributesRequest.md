# PatchedConnectorStorageAttributesRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Bucket** | Pointer to **string** | Cannot contain &amp;, &lt;, &gt;, \&quot; or &#39;, nor the null character. Leading and trailing spaces are removed. Emoji and other characters above 3 bytes in UTF-8 are refused. | [optional] 
**Prefix** | Pointer to **string** | Cannot contain &amp;, &lt;, &gt;, \&quot; or &#39;, nor the null character. Leading and trailing spaces are removed. Emoji and other characters above 3 bytes in UTF-8 are refused. | [optional] 

## Methods

### NewPatchedConnectorStorageAttributesRequest

`func NewPatchedConnectorStorageAttributesRequest() *PatchedConnectorStorageAttributesRequest`

NewPatchedConnectorStorageAttributesRequest instantiates a new PatchedConnectorStorageAttributesRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedConnectorStorageAttributesRequestWithDefaults

`func NewPatchedConnectorStorageAttributesRequestWithDefaults() *PatchedConnectorStorageAttributesRequest`

NewPatchedConnectorStorageAttributesRequestWithDefaults instantiates a new PatchedConnectorStorageAttributesRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBucket

`func (o *PatchedConnectorStorageAttributesRequest) GetBucket() string`

GetBucket returns the Bucket field if non-nil, zero value otherwise.

### GetBucketOk

`func (o *PatchedConnectorStorageAttributesRequest) GetBucketOk() (*string, bool)`

GetBucketOk returns a tuple with the Bucket field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBucket

`func (o *PatchedConnectorStorageAttributesRequest) SetBucket(v string)`

SetBucket sets Bucket field to given value.

### HasBucket

`func (o *PatchedConnectorStorageAttributesRequest) HasBucket() bool`

HasBucket returns a boolean if a field has been set.

### GetPrefix

`func (o *PatchedConnectorStorageAttributesRequest) GetPrefix() string`

GetPrefix returns the Prefix field if non-nil, zero value otherwise.

### GetPrefixOk

`func (o *PatchedConnectorStorageAttributesRequest) GetPrefixOk() (*string, bool)`

GetPrefixOk returns a tuple with the Prefix field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrefix

`func (o *PatchedConnectorStorageAttributesRequest) SetPrefix(v string)`

SetPrefix sets Prefix field to given value.

### HasPrefix

`func (o *PatchedConnectorStorageAttributesRequest) HasPrefix() bool`

HasPrefix returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


