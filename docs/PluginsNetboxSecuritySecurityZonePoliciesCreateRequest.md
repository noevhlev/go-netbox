# PluginsNetboxSecuritySecurityZonePoliciesCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Identifier** | Pointer to **NullableString** |  | [optional] 
**Index** | **int32** |  | 
**Description** | Pointer to **string** |  | [optional] 
**SourceZone** | [**PatchedSecurityZoneAssignmentRequestZone**](PatchedSecurityZoneAssignmentRequestZone.md) |  | 
**SourceAddress** | Pointer to [**[]BriefAddressListRequest**](BriefAddressListRequest.md) |  | [optional] 
**DestinationZone** | [**PatchedSecurityZoneAssignmentRequestZone**](PatchedSecurityZoneAssignmentRequestZone.md) |  | 
**DestinationAddress** | Pointer to [**[]BriefAddressListRequest**](BriefAddressListRequest.md) |  | [optional] 
**Applications** | Pointer to [**[]BriefApplicationRequest**](BriefApplicationRequest.md) |  | [optional] 
**ApplicationSets** | Pointer to [**[]BriefApplicationSetRequest**](BriefApplicationSetRequest.md) |  | [optional] 
**PolicyActions** | [**[]PatchedSecurityZonePolicyRequestPolicyActionsInner**](PatchedSecurityZonePolicyRequestPolicyActionsInner.md) |  | 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]map[string]interface{}** |  | [optional] 

## Methods

### NewPluginsNetboxSecuritySecurityZonePoliciesCreateRequest

`func NewPluginsNetboxSecuritySecurityZonePoliciesCreateRequest(name string, index int32, sourceZone PatchedSecurityZoneAssignmentRequestZone, destinationZone PatchedSecurityZoneAssignmentRequestZone, policyActions []PatchedSecurityZonePolicyRequestPolicyActionsInner, ) *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest`

NewPluginsNetboxSecuritySecurityZonePoliciesCreateRequest instantiates a new PluginsNetboxSecuritySecurityZonePoliciesCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsNetboxSecuritySecurityZonePoliciesCreateRequestWithDefaults

`func NewPluginsNetboxSecuritySecurityZonePoliciesCreateRequestWithDefaults() *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest`

NewPluginsNetboxSecuritySecurityZonePoliciesCreateRequestWithDefaults instantiates a new PluginsNetboxSecuritySecurityZonePoliciesCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) SetName(v string)`

SetName sets Name field to given value.


### GetIdentifier

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetIndex

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetIndex() int32`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetIndexOk() (*int32, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) SetIndex(v int32)`

SetIndex sets Index field to given value.


### GetDescription

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetSourceZone

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetSourceZone() PatchedSecurityZoneAssignmentRequestZone`

GetSourceZone returns the SourceZone field if non-nil, zero value otherwise.

### GetSourceZoneOk

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetSourceZoneOk() (*PatchedSecurityZoneAssignmentRequestZone, bool)`

GetSourceZoneOk returns a tuple with the SourceZone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceZone

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) SetSourceZone(v PatchedSecurityZoneAssignmentRequestZone)`

SetSourceZone sets SourceZone field to given value.


### GetSourceAddress

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetSourceAddress() []BriefAddressListRequest`

GetSourceAddress returns the SourceAddress field if non-nil, zero value otherwise.

### GetSourceAddressOk

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetSourceAddressOk() (*[]BriefAddressListRequest, bool)`

GetSourceAddressOk returns a tuple with the SourceAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceAddress

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) SetSourceAddress(v []BriefAddressListRequest)`

SetSourceAddress sets SourceAddress field to given value.

### HasSourceAddress

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) HasSourceAddress() bool`

HasSourceAddress returns a boolean if a field has been set.

### SetSourceAddressNil

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) SetSourceAddressNil(b bool)`

 SetSourceAddressNil sets the value for SourceAddress to be an explicit nil

### UnsetSourceAddress
`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) UnsetSourceAddress()`

UnsetSourceAddress ensures that no value is present for SourceAddress, not even an explicit nil
### GetDestinationZone

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetDestinationZone() PatchedSecurityZoneAssignmentRequestZone`

GetDestinationZone returns the DestinationZone field if non-nil, zero value otherwise.

### GetDestinationZoneOk

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetDestinationZoneOk() (*PatchedSecurityZoneAssignmentRequestZone, bool)`

GetDestinationZoneOk returns a tuple with the DestinationZone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationZone

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) SetDestinationZone(v PatchedSecurityZoneAssignmentRequestZone)`

SetDestinationZone sets DestinationZone field to given value.


### GetDestinationAddress

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetDestinationAddress() []BriefAddressListRequest`

GetDestinationAddress returns the DestinationAddress field if non-nil, zero value otherwise.

### GetDestinationAddressOk

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetDestinationAddressOk() (*[]BriefAddressListRequest, bool)`

GetDestinationAddressOk returns a tuple with the DestinationAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationAddress

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) SetDestinationAddress(v []BriefAddressListRequest)`

SetDestinationAddress sets DestinationAddress field to given value.

### HasDestinationAddress

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) HasDestinationAddress() bool`

HasDestinationAddress returns a boolean if a field has been set.

### SetDestinationAddressNil

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) SetDestinationAddressNil(b bool)`

 SetDestinationAddressNil sets the value for DestinationAddress to be an explicit nil

### UnsetDestinationAddress
`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) UnsetDestinationAddress()`

UnsetDestinationAddress ensures that no value is present for DestinationAddress, not even an explicit nil
### GetApplications

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetApplications() []BriefApplicationRequest`

GetApplications returns the Applications field if non-nil, zero value otherwise.

### GetApplicationsOk

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetApplicationsOk() (*[]BriefApplicationRequest, bool)`

GetApplicationsOk returns a tuple with the Applications field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplications

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) SetApplications(v []BriefApplicationRequest)`

SetApplications sets Applications field to given value.

### HasApplications

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) HasApplications() bool`

HasApplications returns a boolean if a field has been set.

### SetApplicationsNil

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) SetApplicationsNil(b bool)`

 SetApplicationsNil sets the value for Applications to be an explicit nil

### UnsetApplications
`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) UnsetApplications()`

UnsetApplications ensures that no value is present for Applications, not even an explicit nil
### GetApplicationSets

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetApplicationSets() []BriefApplicationSetRequest`

GetApplicationSets returns the ApplicationSets field if non-nil, zero value otherwise.

### GetApplicationSetsOk

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetApplicationSetsOk() (*[]BriefApplicationSetRequest, bool)`

GetApplicationSetsOk returns a tuple with the ApplicationSets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationSets

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) SetApplicationSets(v []BriefApplicationSetRequest)`

SetApplicationSets sets ApplicationSets field to given value.

### HasApplicationSets

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) HasApplicationSets() bool`

HasApplicationSets returns a boolean if a field has been set.

### SetApplicationSetsNil

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) SetApplicationSetsNil(b bool)`

 SetApplicationSetsNil sets the value for ApplicationSets to be an explicit nil

### UnsetApplicationSets
`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) UnsetApplicationSets()`

UnsetApplicationSets ensures that no value is present for ApplicationSets, not even an explicit nil
### GetPolicyActions

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetPolicyActions() []PatchedSecurityZonePolicyRequestPolicyActionsInner`

GetPolicyActions returns the PolicyActions field if non-nil, zero value otherwise.

### GetPolicyActionsOk

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetPolicyActionsOk() (*[]PatchedSecurityZonePolicyRequestPolicyActionsInner, bool)`

GetPolicyActionsOk returns a tuple with the PolicyActions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicyActions

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) SetPolicyActions(v []PatchedSecurityZonePolicyRequestPolicyActionsInner)`

SetPolicyActions sets PolicyActions field to given value.


### GetComments

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetCustomFields() map[string]map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) GetCustomFieldsOk() (*map[string]map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) SetCustomFields(v map[string]map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *PluginsNetboxSecuritySecurityZonePoliciesCreateRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


