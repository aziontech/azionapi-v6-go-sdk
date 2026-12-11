# CanaryRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Percentage** | **int32** |  | 
**CookieName** | Pointer to **string** | Name of the cookie that pins a visitor to the candidate or to the ACTIVE release. &#x60;__azdeploy_skew&#x60; is reserved for skew protection and is refused. | [optional] 
**CookieTtlSeconds** | Pointer to **int32** |  | [optional] 

## Methods

### NewCanaryRequest

`func NewCanaryRequest(percentage int32, ) *CanaryRequest`

NewCanaryRequest instantiates a new CanaryRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCanaryRequestWithDefaults

`func NewCanaryRequestWithDefaults() *CanaryRequest`

NewCanaryRequestWithDefaults instantiates a new CanaryRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPercentage

`func (o *CanaryRequest) GetPercentage() int32`

GetPercentage returns the Percentage field if non-nil, zero value otherwise.

### GetPercentageOk

`func (o *CanaryRequest) GetPercentageOk() (*int32, bool)`

GetPercentageOk returns a tuple with the Percentage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPercentage

`func (o *CanaryRequest) SetPercentage(v int32)`

SetPercentage sets Percentage field to given value.


### GetCookieName

`func (o *CanaryRequest) GetCookieName() string`

GetCookieName returns the CookieName field if non-nil, zero value otherwise.

### GetCookieNameOk

`func (o *CanaryRequest) GetCookieNameOk() (*string, bool)`

GetCookieNameOk returns a tuple with the CookieName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCookieName

`func (o *CanaryRequest) SetCookieName(v string)`

SetCookieName sets CookieName field to given value.

### HasCookieName

`func (o *CanaryRequest) HasCookieName() bool`

HasCookieName returns a boolean if a field has been set.

### GetCookieTtlSeconds

`func (o *CanaryRequest) GetCookieTtlSeconds() int32`

GetCookieTtlSeconds returns the CookieTtlSeconds field if non-nil, zero value otherwise.

### GetCookieTtlSecondsOk

`func (o *CanaryRequest) GetCookieTtlSecondsOk() (*int32, bool)`

GetCookieTtlSecondsOk returns a tuple with the CookieTtlSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCookieTtlSeconds

`func (o *CanaryRequest) SetCookieTtlSeconds(v int32)`

SetCookieTtlSeconds sets CookieTtlSeconds field to given value.

### HasCookieTtlSeconds

`func (o *CanaryRequest) HasCookieTtlSeconds() bool`

HasCookieTtlSeconds returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


