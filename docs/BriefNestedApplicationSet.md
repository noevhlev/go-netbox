# BriefNestedApplicationSet

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Url** | **string** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Name** | **string** |  | 
**Identifier** | Pointer to **NullableString** |  | [optional] 
**Applications** | Pointer to **[]int32** |  | [optional] 
**ApplicationSets** | Pointer to **[]int32** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewBriefNestedApplicationSet

`func NewBriefNestedApplicationSet(id int32, url string, display string, name string, ) *BriefNestedApplicationSet`

NewBriefNestedApplicationSet instantiates a new BriefNestedApplicationSet object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefNestedApplicationSetWithDefaults

`func NewBriefNestedApplicationSetWithDefaults() *BriefNestedApplicationSet`

NewBriefNestedApplicationSetWithDefaults instantiates a new BriefNestedApplicationSet object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *BriefNestedApplicationSet) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BriefNestedApplicationSet) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BriefNestedApplicationSet) SetId(v int32)`

SetId sets Id field to given value.


### GetUrl

`func (o *BriefNestedApplicationSet) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *BriefNestedApplicationSet) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *BriefNestedApplicationSet) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDisplay

`func (o *BriefNestedApplicationSet) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *BriefNestedApplicationSet) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *BriefNestedApplicationSet) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetName

`func (o *BriefNestedApplicationSet) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BriefNestedApplicationSet) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BriefNestedApplicationSet) SetName(v string)`

SetName sets Name field to given value.


### GetIdentifier

`func (o *BriefNestedApplicationSet) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *BriefNestedApplicationSet) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *BriefNestedApplicationSet) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *BriefNestedApplicationSet) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *BriefNestedApplicationSet) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *BriefNestedApplicationSet) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetApplications

`func (o *BriefNestedApplicationSet) GetApplications() []int32`

GetApplications returns the Applications field if non-nil, zero value otherwise.

### GetApplicationsOk

`func (o *BriefNestedApplicationSet) GetApplicationsOk() (*[]int32, bool)`

GetApplicationsOk returns a tuple with the Applications field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplications

`func (o *BriefNestedApplicationSet) SetApplications(v []int32)`

SetApplications sets Applications field to given value.

### HasApplications

`func (o *BriefNestedApplicationSet) HasApplications() bool`

HasApplications returns a boolean if a field has been set.

### GetApplicationSets

`func (o *BriefNestedApplicationSet) GetApplicationSets() []int32`

GetApplicationSets returns the ApplicationSets field if non-nil, zero value otherwise.

### GetApplicationSetsOk

`func (o *BriefNestedApplicationSet) GetApplicationSetsOk() (*[]int32, bool)`

GetApplicationSetsOk returns a tuple with the ApplicationSets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationSets

`func (o *BriefNestedApplicationSet) SetApplicationSets(v []int32)`

SetApplicationSets sets ApplicationSets field to given value.

### HasApplicationSets

`func (o *BriefNestedApplicationSet) HasApplicationSets() bool`

HasApplicationSets returns a boolean if a field has been set.

### GetDescription

`func (o *BriefNestedApplicationSet) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BriefNestedApplicationSet) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BriefNestedApplicationSet) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BriefNestedApplicationSet) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


