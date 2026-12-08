# Item

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | Pointer to **string** | Item id | [optional] 
**Slug** | Pointer to **string** | Item slug | [optional] 
**Name** | Pointer to **string** | Item name | [optional] 
**Major** | Pointer to **int32** | Major of the item. A new major is a new item. | [optional] 
**Headline** | Pointer to **string** | One-line description | [optional] 
**ItemType** | Pointer to **string** | What the item is | [optional] 
**Pricing** | Pointer to **string** | Pricing model of the item  * &#x60;free&#x60; - free * &#x60;byol&#x60; - byol * &#x60;pay_as_you_go&#x60; - pay_as_you_go * &#x60;request_private_offer&#x60; - request_private_offer | [optional] 
**Dependencies** | Pointer to **[]string** | Products the item requires | [optional] 
**Featured** | Pointer to **bool** | Shown as featured | [optional] 
**NewRelease** | Pointer to **bool** | Shown as a new release | [optional] 
**DemoUrl** | Pointer to **NullableString** | Demo address | [optional] 
**Publisher** | Pointer to [**ItemPublisher**](ItemPublisher.md) |  | [optional] 
**Categories** | Pointer to [**[]ItemCategoriesInner**](ItemCategoriesInner.md) |  | [optional] 
**LatestVersion** | Pointer to **string** | Version shown for the item | [optional] 
**LatestVersionChangelog** | Pointer to **string** | Changelog of that version | [optional] 
**IsGlobal** | Pointer to **bool** | Every account has the item, following latest, without acquiring it | [optional] 
**IsAcquired** | Pointer to **bool** | Whether the account has the item: acquired, or global | [optional] 
**AcquiredTags** | Pointer to **[]string** | Tags the account reaches: latest and every named tag, when it follows the whole item | [optional] 
**AcquiredVersions** | Pointer to **[]string** | Single versions the account acquired | [optional] 
**CreatedAt** | Pointer to **string** | Creation date (ISO-8601) | [optional] 
**LastModified** | Pointer to **string** | Last modification (ISO-8601) | [optional] 

## Methods

### NewItem

`func NewItem() *Item`

NewItem instantiates a new Item object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewItemWithDefaults

`func NewItemWithDefaults() *Item`

NewItemWithDefaults instantiates a new Item object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *Item) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *Item) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *Item) SetId(v string)`

SetId sets Id field to given value.

### HasId

`func (o *Item) HasId() bool`

HasId returns a boolean if a field has been set.

### GetSlug

`func (o *Item) GetSlug() string`

GetSlug returns the Slug field if non-nil, zero value otherwise.

### GetSlugOk

`func (o *Item) GetSlugOk() (*string, bool)`

GetSlugOk returns a tuple with the Slug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlug

`func (o *Item) SetSlug(v string)`

SetSlug sets Slug field to given value.

### HasSlug

`func (o *Item) HasSlug() bool`

HasSlug returns a boolean if a field has been set.

### GetName

`func (o *Item) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *Item) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *Item) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *Item) HasName() bool`

HasName returns a boolean if a field has been set.

### GetMajor

`func (o *Item) GetMajor() int32`

GetMajor returns the Major field if non-nil, zero value otherwise.

### GetMajorOk

`func (o *Item) GetMajorOk() (*int32, bool)`

GetMajorOk returns a tuple with the Major field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMajor

`func (o *Item) SetMajor(v int32)`

SetMajor sets Major field to given value.

### HasMajor

`func (o *Item) HasMajor() bool`

HasMajor returns a boolean if a field has been set.

### GetHeadline

`func (o *Item) GetHeadline() string`

GetHeadline returns the Headline field if non-nil, zero value otherwise.

### GetHeadlineOk

`func (o *Item) GetHeadlineOk() (*string, bool)`

GetHeadlineOk returns a tuple with the Headline field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeadline

`func (o *Item) SetHeadline(v string)`

SetHeadline sets Headline field to given value.

### HasHeadline

`func (o *Item) HasHeadline() bool`

HasHeadline returns a boolean if a field has been set.

### GetItemType

`func (o *Item) GetItemType() string`

GetItemType returns the ItemType field if non-nil, zero value otherwise.

### GetItemTypeOk

`func (o *Item) GetItemTypeOk() (*string, bool)`

GetItemTypeOk returns a tuple with the ItemType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetItemType

`func (o *Item) SetItemType(v string)`

SetItemType sets ItemType field to given value.

### HasItemType

`func (o *Item) HasItemType() bool`

HasItemType returns a boolean if a field has been set.

### GetPricing

`func (o *Item) GetPricing() string`

GetPricing returns the Pricing field if non-nil, zero value otherwise.

### GetPricingOk

`func (o *Item) GetPricingOk() (*string, bool)`

GetPricingOk returns a tuple with the Pricing field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPricing

`func (o *Item) SetPricing(v string)`

SetPricing sets Pricing field to given value.

### HasPricing

`func (o *Item) HasPricing() bool`

HasPricing returns a boolean if a field has been set.

### GetDependencies

`func (o *Item) GetDependencies() []string`

GetDependencies returns the Dependencies field if non-nil, zero value otherwise.

### GetDependenciesOk

`func (o *Item) GetDependenciesOk() (*[]string, bool)`

GetDependenciesOk returns a tuple with the Dependencies field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDependencies

`func (o *Item) SetDependencies(v []string)`

SetDependencies sets Dependencies field to given value.

### HasDependencies

`func (o *Item) HasDependencies() bool`

HasDependencies returns a boolean if a field has been set.

### GetFeatured

`func (o *Item) GetFeatured() bool`

GetFeatured returns the Featured field if non-nil, zero value otherwise.

### GetFeaturedOk

`func (o *Item) GetFeaturedOk() (*bool, bool)`

GetFeaturedOk returns a tuple with the Featured field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFeatured

`func (o *Item) SetFeatured(v bool)`

SetFeatured sets Featured field to given value.

### HasFeatured

`func (o *Item) HasFeatured() bool`

HasFeatured returns a boolean if a field has been set.

### GetNewRelease

`func (o *Item) GetNewRelease() bool`

GetNewRelease returns the NewRelease field if non-nil, zero value otherwise.

### GetNewReleaseOk

`func (o *Item) GetNewReleaseOk() (*bool, bool)`

GetNewReleaseOk returns a tuple with the NewRelease field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNewRelease

`func (o *Item) SetNewRelease(v bool)`

SetNewRelease sets NewRelease field to given value.

### HasNewRelease

`func (o *Item) HasNewRelease() bool`

HasNewRelease returns a boolean if a field has been set.

### GetDemoUrl

`func (o *Item) GetDemoUrl() string`

GetDemoUrl returns the DemoUrl field if non-nil, zero value otherwise.

### GetDemoUrlOk

`func (o *Item) GetDemoUrlOk() (*string, bool)`

GetDemoUrlOk returns a tuple with the DemoUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDemoUrl

`func (o *Item) SetDemoUrl(v string)`

SetDemoUrl sets DemoUrl field to given value.

### HasDemoUrl

`func (o *Item) HasDemoUrl() bool`

HasDemoUrl returns a boolean if a field has been set.

### SetDemoUrlNil

`func (o *Item) SetDemoUrlNil(b bool)`

 SetDemoUrlNil sets the value for DemoUrl to be an explicit nil

### UnsetDemoUrl
`func (o *Item) UnsetDemoUrl()`

UnsetDemoUrl ensures that no value is present for DemoUrl, not even an explicit nil
### GetPublisher

`func (o *Item) GetPublisher() ItemPublisher`

GetPublisher returns the Publisher field if non-nil, zero value otherwise.

### GetPublisherOk

`func (o *Item) GetPublisherOk() (*ItemPublisher, bool)`

GetPublisherOk returns a tuple with the Publisher field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPublisher

`func (o *Item) SetPublisher(v ItemPublisher)`

SetPublisher sets Publisher field to given value.

### HasPublisher

`func (o *Item) HasPublisher() bool`

HasPublisher returns a boolean if a field has been set.

### GetCategories

`func (o *Item) GetCategories() []ItemCategoriesInner`

GetCategories returns the Categories field if non-nil, zero value otherwise.

### GetCategoriesOk

`func (o *Item) GetCategoriesOk() (*[]ItemCategoriesInner, bool)`

GetCategoriesOk returns a tuple with the Categories field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCategories

`func (o *Item) SetCategories(v []ItemCategoriesInner)`

SetCategories sets Categories field to given value.

### HasCategories

`func (o *Item) HasCategories() bool`

HasCategories returns a boolean if a field has been set.

### GetLatestVersion

`func (o *Item) GetLatestVersion() string`

GetLatestVersion returns the LatestVersion field if non-nil, zero value otherwise.

### GetLatestVersionOk

`func (o *Item) GetLatestVersionOk() (*string, bool)`

GetLatestVersionOk returns a tuple with the LatestVersion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLatestVersion

`func (o *Item) SetLatestVersion(v string)`

SetLatestVersion sets LatestVersion field to given value.

### HasLatestVersion

`func (o *Item) HasLatestVersion() bool`

HasLatestVersion returns a boolean if a field has been set.

### GetLatestVersionChangelog

`func (o *Item) GetLatestVersionChangelog() string`

GetLatestVersionChangelog returns the LatestVersionChangelog field if non-nil, zero value otherwise.

### GetLatestVersionChangelogOk

`func (o *Item) GetLatestVersionChangelogOk() (*string, bool)`

GetLatestVersionChangelogOk returns a tuple with the LatestVersionChangelog field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLatestVersionChangelog

`func (o *Item) SetLatestVersionChangelog(v string)`

SetLatestVersionChangelog sets LatestVersionChangelog field to given value.

### HasLatestVersionChangelog

`func (o *Item) HasLatestVersionChangelog() bool`

HasLatestVersionChangelog returns a boolean if a field has been set.

### GetIsGlobal

`func (o *Item) GetIsGlobal() bool`

GetIsGlobal returns the IsGlobal field if non-nil, zero value otherwise.

### GetIsGlobalOk

`func (o *Item) GetIsGlobalOk() (*bool, bool)`

GetIsGlobalOk returns a tuple with the IsGlobal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsGlobal

`func (o *Item) SetIsGlobal(v bool)`

SetIsGlobal sets IsGlobal field to given value.

### HasIsGlobal

`func (o *Item) HasIsGlobal() bool`

HasIsGlobal returns a boolean if a field has been set.

### GetIsAcquired

`func (o *Item) GetIsAcquired() bool`

GetIsAcquired returns the IsAcquired field if non-nil, zero value otherwise.

### GetIsAcquiredOk

`func (o *Item) GetIsAcquiredOk() (*bool, bool)`

GetIsAcquiredOk returns a tuple with the IsAcquired field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsAcquired

`func (o *Item) SetIsAcquired(v bool)`

SetIsAcquired sets IsAcquired field to given value.

### HasIsAcquired

`func (o *Item) HasIsAcquired() bool`

HasIsAcquired returns a boolean if a field has been set.

### GetAcquiredTags

`func (o *Item) GetAcquiredTags() []string`

GetAcquiredTags returns the AcquiredTags field if non-nil, zero value otherwise.

### GetAcquiredTagsOk

`func (o *Item) GetAcquiredTagsOk() (*[]string, bool)`

GetAcquiredTagsOk returns a tuple with the AcquiredTags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcquiredTags

`func (o *Item) SetAcquiredTags(v []string)`

SetAcquiredTags sets AcquiredTags field to given value.

### HasAcquiredTags

`func (o *Item) HasAcquiredTags() bool`

HasAcquiredTags returns a boolean if a field has been set.

### GetAcquiredVersions

`func (o *Item) GetAcquiredVersions() []string`

GetAcquiredVersions returns the AcquiredVersions field if non-nil, zero value otherwise.

### GetAcquiredVersionsOk

`func (o *Item) GetAcquiredVersionsOk() (*[]string, bool)`

GetAcquiredVersionsOk returns a tuple with the AcquiredVersions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAcquiredVersions

`func (o *Item) SetAcquiredVersions(v []string)`

SetAcquiredVersions sets AcquiredVersions field to given value.

### HasAcquiredVersions

`func (o *Item) HasAcquiredVersions() bool`

HasAcquiredVersions returns a boolean if a field has been set.

### GetCreatedAt

`func (o *Item) GetCreatedAt() string`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *Item) GetCreatedAtOk() (*string, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *Item) SetCreatedAt(v string)`

SetCreatedAt sets CreatedAt field to given value.

### HasCreatedAt

`func (o *Item) HasCreatedAt() bool`

HasCreatedAt returns a boolean if a field has been set.

### GetLastModified

`func (o *Item) GetLastModified() string`

GetLastModified returns the LastModified field if non-nil, zero value otherwise.

### GetLastModifiedOk

`func (o *Item) GetLastModifiedOk() (*string, bool)`

GetLastModifiedOk returns a tuple with the LastModified field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastModified

`func (o *Item) SetLastModified(v string)`

SetLastModified sets LastModified field to given value.

### HasLastModified

`func (o *Item) HasLastModified() bool`

HasLastModified returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


