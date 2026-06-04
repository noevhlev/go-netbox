# SecurityZonePolicy

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Url** | **string** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Name** | **string** |  | 
**Identifier** | Pointer to **NullableString** |  | [optional] 
**Index** | **int32** |  | 
**Description** | Pointer to **string** |  | [optional] 
**SourceZone** | [**BriefSecurityZone**](BriefSecurityZone.md) |  | 
**SourceAddress** | Pointer to [**[]BriefAddressList**](BriefAddressList.md) |  | [optional] 
**DestinationZone** | [**BriefSecurityZone**](BriefSecurityZone.md) |  | 
**DestinationAddress** | Pointer to [**[]BriefAddressList**](BriefAddressList.md) |  | [optional] 
**Applications** | Pointer to [**[]BriefApplication**](BriefApplication.md) |  | [optional] 
**ApplicationSets** | Pointer to [**[]BriefApplicationSet**](BriefApplicationSet.md) |  | [optional] 
**PolicyActions** | [**[]PatchedSecurityZonePolicyRequestPolicyActionsInner**](PatchedSecurityZonePolicyRequestPolicyActionsInner.md) |  | 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTag**](NestedTag.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 
**Created** | Pointer to **NullableTime** |  | [optional] [readonly] 
**LastUpdated** | Pointer to **NullableTime** |  | [optional] [readonly] 

## Methods

### NewSecurityZonePolicy

`func NewSecurityZonePolicy(id int32, url string, display string, name string, index int32, sourceZone BriefSecurityZone, destinationZone BriefSecurityZone, policyActions []PatchedSecurityZonePolicyRequestPolicyActionsInner, ) *SecurityZonePolicy`

NewSecurityZonePolicy instantiates a new SecurityZonePolicy object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSecurityZonePolicyWithDefaults

`func NewSecurityZonePolicyWithDefaults() *SecurityZonePolicy`

NewSecurityZonePolicyWithDefaults instantiates a new SecurityZonePolicy object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *SecurityZonePolicy) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *SecurityZonePolicy) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *SecurityZonePolicy) SetId(v int32)`

SetId sets Id field to given value.


### GetUrl

`func (o *SecurityZonePolicy) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *SecurityZonePolicy) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *SecurityZonePolicy) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDisplay

`func (o *SecurityZonePolicy) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *SecurityZonePolicy) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *SecurityZonePolicy) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetName

`func (o *SecurityZonePolicy) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *SecurityZonePolicy) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *SecurityZonePolicy) SetName(v string)`

SetName sets Name field to given value.


### GetIdentifier

`func (o *SecurityZonePolicy) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *SecurityZonePolicy) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *SecurityZonePolicy) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *SecurityZonePolicy) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *SecurityZonePolicy) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *SecurityZonePolicy) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetIndex

`func (o *SecurityZonePolicy) GetIndex() int32`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *SecurityZonePolicy) GetIndexOk() (*int32, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *SecurityZonePolicy) SetIndex(v int32)`

SetIndex sets Index field to given value.


### GetDescription

`func (o *SecurityZonePolicy) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *SecurityZonePolicy) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *SecurityZonePolicy) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *SecurityZonePolicy) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetSourceZone

`func (o *SecurityZonePolicy) GetSourceZone() BriefSecurityZone`

GetSourceZone returns the SourceZone field if non-nil, zero value otherwise.

### GetSourceZoneOk

`func (o *SecurityZonePolicy) GetSourceZoneOk() (*BriefSecurityZone, bool)`

GetSourceZoneOk returns a tuple with the SourceZone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceZone

`func (o *SecurityZonePolicy) SetSourceZone(v BriefSecurityZone)`

SetSourceZone sets SourceZone field to given value.


### GetSourceAddress

`func (o *SecurityZonePolicy) GetSourceAddress() []BriefAddressList`

GetSourceAddress returns the SourceAddress field if non-nil, zero value otherwise.

### GetSourceAddressOk

`func (o *SecurityZonePolicy) GetSourceAddressOk() (*[]BriefAddressList, bool)`

GetSourceAddressOk returns a tuple with the SourceAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceAddress

`func (o *SecurityZonePolicy) SetSourceAddress(v []BriefAddressList)`

SetSourceAddress sets SourceAddress field to given value.

### HasSourceAddress

`func (o *SecurityZonePolicy) HasSourceAddress() bool`

HasSourceAddress returns a boolean if a field has been set.

### SetSourceAddressNil

`func (o *SecurityZonePolicy) SetSourceAddressNil(b bool)`

 SetSourceAddressNil sets the value for SourceAddress to be an explicit nil

### UnsetSourceAddress
`func (o *SecurityZonePolicy) UnsetSourceAddress()`

UnsetSourceAddress ensures that no value is present for SourceAddress, not even an explicit nil
### GetDestinationZone

`func (o *SecurityZonePolicy) GetDestinationZone() BriefSecurityZone`

GetDestinationZone returns the DestinationZone field if non-nil, zero value otherwise.

### GetDestinationZoneOk

`func (o *SecurityZonePolicy) GetDestinationZoneOk() (*BriefSecurityZone, bool)`

GetDestinationZoneOk returns a tuple with the DestinationZone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationZone

`func (o *SecurityZonePolicy) SetDestinationZone(v BriefSecurityZone)`

SetDestinationZone sets DestinationZone field to given value.


### GetDestinationAddress

`func (o *SecurityZonePolicy) GetDestinationAddress() []BriefAddressList`

GetDestinationAddress returns the DestinationAddress field if non-nil, zero value otherwise.

### GetDestinationAddressOk

`func (o *SecurityZonePolicy) GetDestinationAddressOk() (*[]BriefAddressList, bool)`

GetDestinationAddressOk returns a tuple with the DestinationAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationAddress

`func (o *SecurityZonePolicy) SetDestinationAddress(v []BriefAddressList)`

SetDestinationAddress sets DestinationAddress field to given value.

### HasDestinationAddress

`func (o *SecurityZonePolicy) HasDestinationAddress() bool`

HasDestinationAddress returns a boolean if a field has been set.

### SetDestinationAddressNil

`func (o *SecurityZonePolicy) SetDestinationAddressNil(b bool)`

 SetDestinationAddressNil sets the value for DestinationAddress to be an explicit nil

### UnsetDestinationAddress
`func (o *SecurityZonePolicy) UnsetDestinationAddress()`

UnsetDestinationAddress ensures that no value is present for DestinationAddress, not even an explicit nil
### GetApplications

`func (o *SecurityZonePolicy) GetApplications() []BriefApplication`

GetApplications returns the Applications field if non-nil, zero value otherwise.

### GetApplicationsOk

`func (o *SecurityZonePolicy) GetApplicationsOk() (*[]BriefApplication, bool)`

GetApplicationsOk returns a tuple with the Applications field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplications

`func (o *SecurityZonePolicy) SetApplications(v []BriefApplication)`

SetApplications sets Applications field to given value.

### HasApplications

`func (o *SecurityZonePolicy) HasApplications() bool`

HasApplications returns a boolean if a field has been set.

### SetApplicationsNil

`func (o *SecurityZonePolicy) SetApplicationsNil(b bool)`

 SetApplicationsNil sets the value for Applications to be an explicit nil

### UnsetApplications
`func (o *SecurityZonePolicy) UnsetApplications()`

UnsetApplications ensures that no value is present for Applications, not even an explicit nil
### GetApplicationSets

`func (o *SecurityZonePolicy) GetApplicationSets() []BriefApplicationSet`

GetApplicationSets returns the ApplicationSets field if non-nil, zero value otherwise.

### GetApplicationSetsOk

`func (o *SecurityZonePolicy) GetApplicationSetsOk() (*[]BriefApplicationSet, bool)`

GetApplicationSetsOk returns a tuple with the ApplicationSets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationSets

`func (o *SecurityZonePolicy) SetApplicationSets(v []BriefApplicationSet)`

SetApplicationSets sets ApplicationSets field to given value.

### HasApplicationSets

`func (o *SecurityZonePolicy) HasApplicationSets() bool`

HasApplicationSets returns a boolean if a field has been set.

### SetApplicationSetsNil

`func (o *SecurityZonePolicy) SetApplicationSetsNil(b bool)`

 SetApplicationSetsNil sets the value for ApplicationSets to be an explicit nil

### UnsetApplicationSets
`func (o *SecurityZonePolicy) UnsetApplicationSets()`

UnsetApplicationSets ensures that no value is present for ApplicationSets, not even an explicit nil
### GetPolicyActions

`func (o *SecurityZonePolicy) GetPolicyActions() []PatchedSecurityZonePolicyRequestPolicyActionsInner`

GetPolicyActions returns the PolicyActions field if non-nil, zero value otherwise.

### GetPolicyActionsOk

`func (o *SecurityZonePolicy) GetPolicyActionsOk() (*[]PatchedSecurityZonePolicyRequestPolicyActionsInner, bool)`

GetPolicyActionsOk returns a tuple with the PolicyActions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicyActions

`func (o *SecurityZonePolicy) SetPolicyActions(v []PatchedSecurityZonePolicyRequestPolicyActionsInner)`

SetPolicyActions sets PolicyActions field to given value.


### GetComments

`func (o *SecurityZonePolicy) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *SecurityZonePolicy) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *SecurityZonePolicy) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *SecurityZonePolicy) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *SecurityZonePolicy) GetTags() []NestedTag`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *SecurityZonePolicy) GetTagsOk() (*[]NestedTag, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *SecurityZonePolicy) SetTags(v []NestedTag)`

SetTags sets Tags field to given value.

### HasTags

`func (o *SecurityZonePolicy) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *SecurityZonePolicy) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *SecurityZonePolicy) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *SecurityZonePolicy) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *SecurityZonePolicy) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.

### GetCreated

`func (o *SecurityZonePolicy) GetCreated() time.Time`

GetCreated returns the Created field if non-nil, zero value otherwise.

### GetCreatedOk

`func (o *SecurityZonePolicy) GetCreatedOk() (*time.Time, bool)`

GetCreatedOk returns a tuple with the Created field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreated

`func (o *SecurityZonePolicy) SetCreated(v time.Time)`

SetCreated sets Created field to given value.

### HasCreated

`func (o *SecurityZonePolicy) HasCreated() bool`

HasCreated returns a boolean if a field has been set.

### SetCreatedNil

`func (o *SecurityZonePolicy) SetCreatedNil(b bool)`

 SetCreatedNil sets the value for Created to be an explicit nil

### UnsetCreated
`func (o *SecurityZonePolicy) UnsetCreated()`

UnsetCreated ensures that no value is present for Created, not even an explicit nil
### GetLastUpdated

`func (o *SecurityZonePolicy) GetLastUpdated() time.Time`

GetLastUpdated returns the LastUpdated field if non-nil, zero value otherwise.

### GetLastUpdatedOk

`func (o *SecurityZonePolicy) GetLastUpdatedOk() (*time.Time, bool)`

GetLastUpdatedOk returns a tuple with the LastUpdated field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastUpdated

`func (o *SecurityZonePolicy) SetLastUpdated(v time.Time)`

SetLastUpdated sets LastUpdated field to given value.

### HasLastUpdated

`func (o *SecurityZonePolicy) HasLastUpdated() bool`

HasLastUpdated returns a boolean if a field has been set.

### SetLastUpdatedNil

`func (o *SecurityZonePolicy) SetLastUpdatedNil(b bool)`

 SetLastUpdatedNil sets the value for LastUpdated to be an explicit nil

### UnsetLastUpdated
`func (o *SecurityZonePolicy) UnsetLastUpdated()`

UnsetLastUpdated ensures that no value is present for LastUpdated, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


