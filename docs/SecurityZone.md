# SecurityZone

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Url** | **string** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Name** | **string** |  | 
**Identifier** | Pointer to **NullableString** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Tenant** | Pointer to [**NullableBriefTenant**](BriefTenant.md) |  | [optional] 
**SourcePolicyCount** | **int32** |  | [readonly] 
**DestinationPolicyCount** | **int32** |  | [readonly] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTag**](NestedTag.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 
**Created** | Pointer to **NullableTime** |  | [optional] [readonly] 
**LastUpdated** | Pointer to **NullableTime** |  | [optional] [readonly] 

## Methods

### NewSecurityZone

`func NewSecurityZone(id int32, url string, display string, name string, sourcePolicyCount int32, destinationPolicyCount int32, ) *SecurityZone`

NewSecurityZone instantiates a new SecurityZone object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSecurityZoneWithDefaults

`func NewSecurityZoneWithDefaults() *SecurityZone`

NewSecurityZoneWithDefaults instantiates a new SecurityZone object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *SecurityZone) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *SecurityZone) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *SecurityZone) SetId(v int32)`

SetId sets Id field to given value.


### GetUrl

`func (o *SecurityZone) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *SecurityZone) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *SecurityZone) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDisplay

`func (o *SecurityZone) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *SecurityZone) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *SecurityZone) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetName

`func (o *SecurityZone) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *SecurityZone) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *SecurityZone) SetName(v string)`

SetName sets Name field to given value.


### GetIdentifier

`func (o *SecurityZone) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *SecurityZone) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *SecurityZone) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *SecurityZone) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *SecurityZone) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *SecurityZone) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetDescription

`func (o *SecurityZone) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *SecurityZone) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *SecurityZone) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *SecurityZone) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetTenant

`func (o *SecurityZone) GetTenant() BriefTenant`

GetTenant returns the Tenant field if non-nil, zero value otherwise.

### GetTenantOk

`func (o *SecurityZone) GetTenantOk() (*BriefTenant, bool)`

GetTenantOk returns a tuple with the Tenant field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenant

`func (o *SecurityZone) SetTenant(v BriefTenant)`

SetTenant sets Tenant field to given value.

### HasTenant

`func (o *SecurityZone) HasTenant() bool`

HasTenant returns a boolean if a field has been set.

### SetTenantNil

`func (o *SecurityZone) SetTenantNil(b bool)`

 SetTenantNil sets the value for Tenant to be an explicit nil

### UnsetTenant
`func (o *SecurityZone) UnsetTenant()`

UnsetTenant ensures that no value is present for Tenant, not even an explicit nil
### GetSourcePolicyCount

`func (o *SecurityZone) GetSourcePolicyCount() int32`

GetSourcePolicyCount returns the SourcePolicyCount field if non-nil, zero value otherwise.

### GetSourcePolicyCountOk

`func (o *SecurityZone) GetSourcePolicyCountOk() (*int32, bool)`

GetSourcePolicyCountOk returns a tuple with the SourcePolicyCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePolicyCount

`func (o *SecurityZone) SetSourcePolicyCount(v int32)`

SetSourcePolicyCount sets SourcePolicyCount field to given value.


### GetDestinationPolicyCount

`func (o *SecurityZone) GetDestinationPolicyCount() int32`

GetDestinationPolicyCount returns the DestinationPolicyCount field if non-nil, zero value otherwise.

### GetDestinationPolicyCountOk

`func (o *SecurityZone) GetDestinationPolicyCountOk() (*int32, bool)`

GetDestinationPolicyCountOk returns a tuple with the DestinationPolicyCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationPolicyCount

`func (o *SecurityZone) SetDestinationPolicyCount(v int32)`

SetDestinationPolicyCount sets DestinationPolicyCount field to given value.


### GetComments

`func (o *SecurityZone) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *SecurityZone) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *SecurityZone) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *SecurityZone) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *SecurityZone) GetTags() []NestedTag`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *SecurityZone) GetTagsOk() (*[]NestedTag, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *SecurityZone) SetTags(v []NestedTag)`

SetTags sets Tags field to given value.

### HasTags

`func (o *SecurityZone) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *SecurityZone) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *SecurityZone) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *SecurityZone) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *SecurityZone) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.

### GetCreated

`func (o *SecurityZone) GetCreated() time.Time`

GetCreated returns the Created field if non-nil, zero value otherwise.

### GetCreatedOk

`func (o *SecurityZone) GetCreatedOk() (*time.Time, bool)`

GetCreatedOk returns a tuple with the Created field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreated

`func (o *SecurityZone) SetCreated(v time.Time)`

SetCreated sets Created field to given value.

### HasCreated

`func (o *SecurityZone) HasCreated() bool`

HasCreated returns a boolean if a field has been set.

### SetCreatedNil

`func (o *SecurityZone) SetCreatedNil(b bool)`

 SetCreatedNil sets the value for Created to be an explicit nil

### UnsetCreated
`func (o *SecurityZone) UnsetCreated()`

UnsetCreated ensures that no value is present for Created, not even an explicit nil
### GetLastUpdated

`func (o *SecurityZone) GetLastUpdated() time.Time`

GetLastUpdated returns the LastUpdated field if non-nil, zero value otherwise.

### GetLastUpdatedOk

`func (o *SecurityZone) GetLastUpdatedOk() (*time.Time, bool)`

GetLastUpdatedOk returns a tuple with the LastUpdated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastUpdated

`func (o *SecurityZone) SetLastUpdated(v time.Time)`

SetLastUpdated sets LastUpdated field to given value.

### HasLastUpdated

`func (o *SecurityZone) HasLastUpdated() bool`

HasLastUpdated returns a boolean if a field has been set.

### SetLastUpdatedNil

`func (o *SecurityZone) SetLastUpdatedNil(b bool)`

 SetLastUpdatedNil sets the value for LastUpdated to be an explicit nil

### UnsetLastUpdated
`func (o *SecurityZone) UnsetLastUpdated()`

UnsetLastUpdated ensures that no value is present for LastUpdated, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


