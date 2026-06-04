# PatchedApplicationSetRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** |  | [optional] 
**Identifier** | Pointer to **NullableString** |  | [optional] 
**Applications** | Pointer to [**[]BriefApplicationRequest**](BriefApplicationRequest.md) |  | [optional] 
**ApplicationSets** | Pointer to [**[]BriefNestedApplicationSetRequest**](BriefNestedApplicationSetRequest.md) |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Tenant** | Pointer to [**NullableASNRangeRequestTenant**](ASNRangeRequestTenant.md) |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 

## Methods

### NewPatchedApplicationSetRequest

`func NewPatchedApplicationSetRequest() *PatchedApplicationSetRequest`

NewPatchedApplicationSetRequest instantiates a new PatchedApplicationSetRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedApplicationSetRequestWithDefaults

`func NewPatchedApplicationSetRequestWithDefaults() *PatchedApplicationSetRequest`

NewPatchedApplicationSetRequestWithDefaults instantiates a new PatchedApplicationSetRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PatchedApplicationSetRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PatchedApplicationSetRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PatchedApplicationSetRequest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *PatchedApplicationSetRequest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetIdentifier

`func (o *PatchedApplicationSetRequest) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *PatchedApplicationSetRequest) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *PatchedApplicationSetRequest) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *PatchedApplicationSetRequest) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *PatchedApplicationSetRequest) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *PatchedApplicationSetRequest) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetApplications

`func (o *PatchedApplicationSetRequest) GetApplications() []BriefApplicationRequest`

GetApplications returns the Applications field if non-nil, zero value otherwise.

### GetApplicationsOk

`func (o *PatchedApplicationSetRequest) GetApplicationsOk() (*[]BriefApplicationRequest, bool)`

GetApplicationsOk returns a tuple with the Applications field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplications

`func (o *PatchedApplicationSetRequest) SetApplications(v []BriefApplicationRequest)`

SetApplications sets Applications field to given value.

### HasApplications

`func (o *PatchedApplicationSetRequest) HasApplications() bool`

HasApplications returns a boolean if a field has been set.

### SetApplicationsNil

`func (o *PatchedApplicationSetRequest) SetApplicationsNil(b bool)`

 SetApplicationsNil sets the value for Applications to be an explicit nil

### UnsetApplications
`func (o *PatchedApplicationSetRequest) UnsetApplications()`

UnsetApplications ensures that no value is present for Applications, not even an explicit nil
### GetApplicationSets

`func (o *PatchedApplicationSetRequest) GetApplicationSets() []BriefNestedApplicationSetRequest`

GetApplicationSets returns the ApplicationSets field if non-nil, zero value otherwise.

### GetApplicationSetsOk

`func (o *PatchedApplicationSetRequest) GetApplicationSetsOk() (*[]BriefNestedApplicationSetRequest, bool)`

GetApplicationSetsOk returns a tuple with the ApplicationSets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationSets

`func (o *PatchedApplicationSetRequest) SetApplicationSets(v []BriefNestedApplicationSetRequest)`

SetApplicationSets sets ApplicationSets field to given value.

### HasApplicationSets

`func (o *PatchedApplicationSetRequest) HasApplicationSets() bool`

HasApplicationSets returns a boolean if a field has been set.

### SetApplicationSetsNil

`func (o *PatchedApplicationSetRequest) SetApplicationSetsNil(b bool)`

 SetApplicationSetsNil sets the value for ApplicationSets to be an explicit nil

### UnsetApplicationSets
`func (o *PatchedApplicationSetRequest) UnsetApplicationSets()`

UnsetApplicationSets ensures that no value is present for ApplicationSets, not even an explicit nil
### GetDescription

`func (o *PatchedApplicationSetRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PatchedApplicationSetRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PatchedApplicationSetRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PatchedApplicationSetRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetTenant

`func (o *PatchedApplicationSetRequest) GetTenant() ASNRangeRequestTenant`

GetTenant returns the Tenant field if non-nil, zero value otherwise.

### GetTenantOk

`func (o *PatchedApplicationSetRequest) GetTenantOk() (*ASNRangeRequestTenant, bool)`

GetTenantOk returns a tuple with the Tenant field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenant

`func (o *PatchedApplicationSetRequest) SetTenant(v ASNRangeRequestTenant)`

SetTenant sets Tenant field to given value.

### HasTenant

`func (o *PatchedApplicationSetRequest) HasTenant() bool`

HasTenant returns a boolean if a field has been set.

### SetTenantNil

`func (o *PatchedApplicationSetRequest) SetTenantNil(b bool)`

 SetTenantNil sets the value for Tenant to be an explicit nil

### UnsetTenant
`func (o *PatchedApplicationSetRequest) UnsetTenant()`

UnsetTenant ensures that no value is present for Tenant, not even an explicit nil
### GetComments

`func (o *PatchedApplicationSetRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PatchedApplicationSetRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PatchedApplicationSetRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PatchedApplicationSetRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *PatchedApplicationSetRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PatchedApplicationSetRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PatchedApplicationSetRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PatchedApplicationSetRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *PatchedApplicationSetRequest) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *PatchedApplicationSetRequest) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *PatchedApplicationSetRequest) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *PatchedApplicationSetRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


