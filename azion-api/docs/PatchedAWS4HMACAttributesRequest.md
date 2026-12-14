# PatchedAWS4HMACAttributesRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Region** | Pointer to **string** | Cannot contain &amp;, &lt;, &gt;, \&quot; or &#39;, nor the null character. Leading and trailing spaces are removed. Emoji and other characters above 3 bytes in UTF-8 are refused. | [optional] 
**Service** | Pointer to **string** | Cannot contain &amp;, &lt;, &gt;, \&quot; or &#39;, nor the null character. Leading and trailing spaces are removed. Emoji and other characters above 3 bytes in UTF-8 are refused. | [optional] 
**AccessKey** | Pointer to **string** | Cannot contain &amp;, &lt;, &gt;, \&quot; or &#39;, nor the null character. Leading and trailing spaces are removed. Emoji and other characters above 3 bytes in UTF-8 are refused. | [optional] 
**SecretKey** | Pointer to **string** | Required on create, on the connector&#39;s first HMAC configuration and when access_key changes. Leave it out to keep the stored secret. Cannot contain &amp;, &lt;, &gt;, \&quot; or &#39;, nor the null character. Leading and trailing spaces are removed. Emoji and other characters above 3 bytes in UTF-8 are refused. | [optional] 

## Methods

### NewPatchedAWS4HMACAttributesRequest

`func NewPatchedAWS4HMACAttributesRequest() *PatchedAWS4HMACAttributesRequest`

NewPatchedAWS4HMACAttributesRequest instantiates a new PatchedAWS4HMACAttributesRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedAWS4HMACAttributesRequestWithDefaults

`func NewPatchedAWS4HMACAttributesRequestWithDefaults() *PatchedAWS4HMACAttributesRequest`

NewPatchedAWS4HMACAttributesRequestWithDefaults instantiates a new PatchedAWS4HMACAttributesRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRegion

`func (o *PatchedAWS4HMACAttributesRequest) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *PatchedAWS4HMACAttributesRequest) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *PatchedAWS4HMACAttributesRequest) SetRegion(v string)`

SetRegion sets Region field to given value.

### HasRegion

`func (o *PatchedAWS4HMACAttributesRequest) HasRegion() bool`

HasRegion returns a boolean if a field has been set.

### GetService

`func (o *PatchedAWS4HMACAttributesRequest) GetService() string`

GetService returns the Service field if non-nil, zero value otherwise.

### GetServiceOk

`func (o *PatchedAWS4HMACAttributesRequest) GetServiceOk() (*string, bool)`

GetServiceOk returns a tuple with the Service field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetService

`func (o *PatchedAWS4HMACAttributesRequest) SetService(v string)`

SetService sets Service field to given value.

### HasService

`func (o *PatchedAWS4HMACAttributesRequest) HasService() bool`

HasService returns a boolean if a field has been set.

### GetAccessKey

`func (o *PatchedAWS4HMACAttributesRequest) GetAccessKey() string`

GetAccessKey returns the AccessKey field if non-nil, zero value otherwise.

### GetAccessKeyOk

`func (o *PatchedAWS4HMACAttributesRequest) GetAccessKeyOk() (*string, bool)`

GetAccessKeyOk returns a tuple with the AccessKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccessKey

`func (o *PatchedAWS4HMACAttributesRequest) SetAccessKey(v string)`

SetAccessKey sets AccessKey field to given value.

### HasAccessKey

`func (o *PatchedAWS4HMACAttributesRequest) HasAccessKey() bool`

HasAccessKey returns a boolean if a field has been set.

### GetSecretKey

`func (o *PatchedAWS4HMACAttributesRequest) GetSecretKey() string`

GetSecretKey returns the SecretKey field if non-nil, zero value otherwise.

### GetSecretKeyOk

`func (o *PatchedAWS4HMACAttributesRequest) GetSecretKeyOk() (*string, bool)`

GetSecretKeyOk returns a tuple with the SecretKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecretKey

`func (o *PatchedAWS4HMACAttributesRequest) SetSecretKey(v string)`

SetSecretKey sets SecretKey field to given value.

### HasSecretKey

`func (o *PatchedAWS4HMACAttributesRequest) HasSecretKey() bool`

HasSecretKey returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


