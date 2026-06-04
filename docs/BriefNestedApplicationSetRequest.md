# BriefNestedApplicationSetRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Identifier** | Pointer to **NullableString** |  | [optional] 
**Applications** | Pointer to **[]int32** |  | [optional] 
**ApplicationSets** | Pointer to **[]int32** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewBriefNestedApplicationSetRequest

`func NewBriefNestedApplicationSetRequest(name string, ) *BriefNestedApplicationSetRequest`

NewBriefNestedApplicationSetRequest instantiates a new BriefNestedApplicationSetRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefNestedApplicationSetRequestWithDefaults

`func NewBriefNestedApplicationSetRequestWithDefaults() *BriefNestedApplicationSetRequest`

NewBriefNestedApplicationSetRequestWithDefaults instantiates a new BriefNestedApplicationSetRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *BriefNestedApplicationSetRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BriefNestedApplicationSetRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BriefNestedApplicationSetRequest) SetName(v string)`

SetName sets Name field to given value.


### GetIdentifier

`func (o *BriefNestedApplicationSetRequest) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *BriefNestedApplicationSetRequest) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *BriefNestedApplicationSetRequest) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *BriefNestedApplicationSetRequest) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *BriefNestedApplicationSetRequest) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *BriefNestedApplicationSetRequest) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetApplications

`func (o *BriefNestedApplicationSetRequest) GetApplications() []int32`

GetApplications returns the Applications field if non-nil, zero value otherwise.

### GetApplicationsOk

`func (o *BriefNestedApplicationSetRequest) GetApplicationsOk() (*[]int32, bool)`

GetApplicationsOk returns a tuple with the Applications field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplications

`func (o *BriefNestedApplicationSetRequest) SetApplications(v []int32)`

SetApplications sets Applications field to given value.

### HasApplications

`func (o *BriefNestedApplicationSetRequest) HasApplications() bool`

HasApplications returns a boolean if a field has been set.

### GetApplicationSets

`func (o *BriefNestedApplicationSetRequest) GetApplicationSets() []int32`

GetApplicationSets returns the ApplicationSets field if non-nil, zero value otherwise.

### GetApplicationSetsOk

`func (o *BriefNestedApplicationSetRequest) GetApplicationSetsOk() (*[]int32, bool)`

GetApplicationSetsOk returns a tuple with the ApplicationSets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationSets

`func (o *BriefNestedApplicationSetRequest) SetApplicationSets(v []int32)`

SetApplicationSets sets ApplicationSets field to given value.

### HasApplicationSets

`func (o *BriefNestedApplicationSetRequest) HasApplicationSets() bool`

HasApplicationSets returns a boolean if a field has been set.

### GetDescription

`func (o *BriefNestedApplicationSetRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BriefNestedApplicationSetRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BriefNestedApplicationSetRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BriefNestedApplicationSetRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


