# ApplicationSetAssignmentRequestApplicationSet

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Identifier** | Pointer to **NullableString** |  | [optional] 
**Applications** | Pointer to [**[]BriefApplicationRequest**](BriefApplicationRequest.md) |  | [optional] 
**ApplicationSets** | Pointer to [**[]BriefNestedApplicationSetRequest**](BriefNestedApplicationSetRequest.md) |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewApplicationSetAssignmentRequestApplicationSet

`func NewApplicationSetAssignmentRequestApplicationSet(name string, ) *ApplicationSetAssignmentRequestApplicationSet`

NewApplicationSetAssignmentRequestApplicationSet instantiates a new ApplicationSetAssignmentRequestApplicationSet object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApplicationSetAssignmentRequestApplicationSetWithDefaults

`func NewApplicationSetAssignmentRequestApplicationSetWithDefaults() *ApplicationSetAssignmentRequestApplicationSet`

NewApplicationSetAssignmentRequestApplicationSetWithDefaults instantiates a new ApplicationSetAssignmentRequestApplicationSet object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *ApplicationSetAssignmentRequestApplicationSet) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ApplicationSetAssignmentRequestApplicationSet) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ApplicationSetAssignmentRequestApplicationSet) SetName(v string)`

SetName sets Name field to given value.


### GetIdentifier

`func (o *ApplicationSetAssignmentRequestApplicationSet) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *ApplicationSetAssignmentRequestApplicationSet) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *ApplicationSetAssignmentRequestApplicationSet) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *ApplicationSetAssignmentRequestApplicationSet) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *ApplicationSetAssignmentRequestApplicationSet) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *ApplicationSetAssignmentRequestApplicationSet) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetApplications

`func (o *ApplicationSetAssignmentRequestApplicationSet) GetApplications() []BriefApplicationRequest`

GetApplications returns the Applications field if non-nil, zero value otherwise.

### GetApplicationsOk

`func (o *ApplicationSetAssignmentRequestApplicationSet) GetApplicationsOk() (*[]BriefApplicationRequest, bool)`

GetApplicationsOk returns a tuple with the Applications field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplications

`func (o *ApplicationSetAssignmentRequestApplicationSet) SetApplications(v []BriefApplicationRequest)`

SetApplications sets Applications field to given value.

### HasApplications

`func (o *ApplicationSetAssignmentRequestApplicationSet) HasApplications() bool`

HasApplications returns a boolean if a field has been set.

### SetApplicationsNil

`func (o *ApplicationSetAssignmentRequestApplicationSet) SetApplicationsNil(b bool)`

 SetApplicationsNil sets the value for Applications to be an explicit nil

### UnsetApplications
`func (o *ApplicationSetAssignmentRequestApplicationSet) UnsetApplications()`

UnsetApplications ensures that no value is present for Applications, not even an explicit nil
### GetApplicationSets

`func (o *ApplicationSetAssignmentRequestApplicationSet) GetApplicationSets() []BriefNestedApplicationSetRequest`

GetApplicationSets returns the ApplicationSets field if non-nil, zero value otherwise.

### GetApplicationSetsOk

`func (o *ApplicationSetAssignmentRequestApplicationSet) GetApplicationSetsOk() (*[]BriefNestedApplicationSetRequest, bool)`

GetApplicationSetsOk returns a tuple with the ApplicationSets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationSets

`func (o *ApplicationSetAssignmentRequestApplicationSet) SetApplicationSets(v []BriefNestedApplicationSetRequest)`

SetApplicationSets sets ApplicationSets field to given value.

### HasApplicationSets

`func (o *ApplicationSetAssignmentRequestApplicationSet) HasApplicationSets() bool`

HasApplicationSets returns a boolean if a field has been set.

### SetApplicationSetsNil

`func (o *ApplicationSetAssignmentRequestApplicationSet) SetApplicationSetsNil(b bool)`

 SetApplicationSetsNil sets the value for ApplicationSets to be an explicit nil

### UnsetApplicationSets
`func (o *ApplicationSetAssignmentRequestApplicationSet) UnsetApplicationSets()`

UnsetApplicationSets ensures that no value is present for ApplicationSets, not even an explicit nil
### GetDescription

`func (o *ApplicationSetAssignmentRequestApplicationSet) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ApplicationSetAssignmentRequestApplicationSet) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ApplicationSetAssignmentRequestApplicationSet) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *ApplicationSetAssignmentRequestApplicationSet) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


