# PatchedSecurityZonePolicyRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** |  | [optional] 
**Identifier** | Pointer to **NullableString** |  | [optional] 
**Index** | Pointer to **int32** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**SourceZone** | Pointer to [**PatchedSecurityZoneAssignmentRequestZone**](PatchedSecurityZoneAssignmentRequestZone.md) |  | [optional] 
**SourceAddress** | Pointer to [**[]BriefAddressListRequest**](BriefAddressListRequest.md) |  | [optional] 
**DestinationZone** | Pointer to [**PatchedSecurityZoneAssignmentRequestZone**](PatchedSecurityZoneAssignmentRequestZone.md) |  | [optional] 
**DestinationAddress** | Pointer to [**[]BriefAddressListRequest**](BriefAddressListRequest.md) |  | [optional] 
**Applications** | Pointer to [**[]BriefApplicationRequest**](BriefApplicationRequest.md) |  | [optional] 
**ApplicationSets** | Pointer to [**[]BriefApplicationSetRequest**](BriefApplicationSetRequest.md) |  | [optional] 
**PolicyActions** | Pointer to [**[]PatchedSecurityZonePolicyRequestPolicyActionsInner**](PatchedSecurityZonePolicyRequestPolicyActionsInner.md) |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 

## Methods

### NewPatchedSecurityZonePolicyRequest

`func NewPatchedSecurityZonePolicyRequest() *PatchedSecurityZonePolicyRequest`

NewPatchedSecurityZonePolicyRequest instantiates a new PatchedSecurityZonePolicyRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedSecurityZonePolicyRequestWithDefaults

`func NewPatchedSecurityZonePolicyRequestWithDefaults() *PatchedSecurityZonePolicyRequest`

NewPatchedSecurityZonePolicyRequestWithDefaults instantiates a new PatchedSecurityZonePolicyRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PatchedSecurityZonePolicyRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PatchedSecurityZonePolicyRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PatchedSecurityZonePolicyRequest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *PatchedSecurityZonePolicyRequest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetIdentifier

`func (o *PatchedSecurityZonePolicyRequest) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *PatchedSecurityZonePolicyRequest) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *PatchedSecurityZonePolicyRequest) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *PatchedSecurityZonePolicyRequest) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *PatchedSecurityZonePolicyRequest) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *PatchedSecurityZonePolicyRequest) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetIndex

`func (o *PatchedSecurityZonePolicyRequest) GetIndex() int32`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *PatchedSecurityZonePolicyRequest) GetIndexOk() (*int32, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *PatchedSecurityZonePolicyRequest) SetIndex(v int32)`

SetIndex sets Index field to given value.

### HasIndex

`func (o *PatchedSecurityZonePolicyRequest) HasIndex() bool`

HasIndex returns a boolean if a field has been set.

### GetDescription

`func (o *PatchedSecurityZonePolicyRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PatchedSecurityZonePolicyRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PatchedSecurityZonePolicyRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PatchedSecurityZonePolicyRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetSourceZone

`func (o *PatchedSecurityZonePolicyRequest) GetSourceZone() PatchedSecurityZoneAssignmentRequestZone`

GetSourceZone returns the SourceZone field if non-nil, zero value otherwise.

### GetSourceZoneOk

`func (o *PatchedSecurityZonePolicyRequest) GetSourceZoneOk() (*PatchedSecurityZoneAssignmentRequestZone, bool)`

GetSourceZoneOk returns a tuple with the SourceZone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceZone

`func (o *PatchedSecurityZonePolicyRequest) SetSourceZone(v PatchedSecurityZoneAssignmentRequestZone)`

SetSourceZone sets SourceZone field to given value.

### HasSourceZone

`func (o *PatchedSecurityZonePolicyRequest) HasSourceZone() bool`

HasSourceZone returns a boolean if a field has been set.

### GetSourceAddress

`func (o *PatchedSecurityZonePolicyRequest) GetSourceAddress() []BriefAddressListRequest`

GetSourceAddress returns the SourceAddress field if non-nil, zero value otherwise.

### GetSourceAddressOk

`func (o *PatchedSecurityZonePolicyRequest) GetSourceAddressOk() (*[]BriefAddressListRequest, bool)`

GetSourceAddressOk returns a tuple with the SourceAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceAddress

`func (o *PatchedSecurityZonePolicyRequest) SetSourceAddress(v []BriefAddressListRequest)`

SetSourceAddress sets SourceAddress field to given value.

### HasSourceAddress

`func (o *PatchedSecurityZonePolicyRequest) HasSourceAddress() bool`

HasSourceAddress returns a boolean if a field has been set.

### SetSourceAddressNil

`func (o *PatchedSecurityZonePolicyRequest) SetSourceAddressNil(b bool)`

 SetSourceAddressNil sets the value for SourceAddress to be an explicit nil

### UnsetSourceAddress
`func (o *PatchedSecurityZonePolicyRequest) UnsetSourceAddress()`

UnsetSourceAddress ensures that no value is present for SourceAddress, not even an explicit nil
### GetDestinationZone

`func (o *PatchedSecurityZonePolicyRequest) GetDestinationZone() PatchedSecurityZoneAssignmentRequestZone`

GetDestinationZone returns the DestinationZone field if non-nil, zero value otherwise.

### GetDestinationZoneOk

`func (o *PatchedSecurityZonePolicyRequest) GetDestinationZoneOk() (*PatchedSecurityZoneAssignmentRequestZone, bool)`

GetDestinationZoneOk returns a tuple with the DestinationZone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationZone

`func (o *PatchedSecurityZonePolicyRequest) SetDestinationZone(v PatchedSecurityZoneAssignmentRequestZone)`

SetDestinationZone sets DestinationZone field to given value.

### HasDestinationZone

`func (o *PatchedSecurityZonePolicyRequest) HasDestinationZone() bool`

HasDestinationZone returns a boolean if a field has been set.

### GetDestinationAddress

`func (o *PatchedSecurityZonePolicyRequest) GetDestinationAddress() []BriefAddressListRequest`

GetDestinationAddress returns the DestinationAddress field if non-nil, zero value otherwise.

### GetDestinationAddressOk

`func (o *PatchedSecurityZonePolicyRequest) GetDestinationAddressOk() (*[]BriefAddressListRequest, bool)`

GetDestinationAddressOk returns a tuple with the DestinationAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationAddress

`func (o *PatchedSecurityZonePolicyRequest) SetDestinationAddress(v []BriefAddressListRequest)`

SetDestinationAddress sets DestinationAddress field to given value.

### HasDestinationAddress

`func (o *PatchedSecurityZonePolicyRequest) HasDestinationAddress() bool`

HasDestinationAddress returns a boolean if a field has been set.

### SetDestinationAddressNil

`func (o *PatchedSecurityZonePolicyRequest) SetDestinationAddressNil(b bool)`

 SetDestinationAddressNil sets the value for DestinationAddress to be an explicit nil

### UnsetDestinationAddress
`func (o *PatchedSecurityZonePolicyRequest) UnsetDestinationAddress()`

UnsetDestinationAddress ensures that no value is present for DestinationAddress, not even an explicit nil
### GetApplications

`func (o *PatchedSecurityZonePolicyRequest) GetApplications() []BriefApplicationRequest`

GetApplications returns the Applications field if non-nil, zero value otherwise.

### GetApplicationsOk

`func (o *PatchedSecurityZonePolicyRequest) GetApplicationsOk() (*[]BriefApplicationRequest, bool)`

GetApplicationsOk returns a tuple with the Applications field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplications

`func (o *PatchedSecurityZonePolicyRequest) SetApplications(v []BriefApplicationRequest)`

SetApplications sets Applications field to given value.

### HasApplications

`func (o *PatchedSecurityZonePolicyRequest) HasApplications() bool`

HasApplications returns a boolean if a field has been set.

### SetApplicationsNil

`func (o *PatchedSecurityZonePolicyRequest) SetApplicationsNil(b bool)`

 SetApplicationsNil sets the value for Applications to be an explicit nil

### UnsetApplications
`func (o *PatchedSecurityZonePolicyRequest) UnsetApplications()`

UnsetApplications ensures that no value is present for Applications, not even an explicit nil
### GetApplicationSets

`func (o *PatchedSecurityZonePolicyRequest) GetApplicationSets() []BriefApplicationSetRequest`

GetApplicationSets returns the ApplicationSets field if non-nil, zero value otherwise.

### GetApplicationSetsOk

`func (o *PatchedSecurityZonePolicyRequest) GetApplicationSetsOk() (*[]BriefApplicationSetRequest, bool)`

GetApplicationSetsOk returns a tuple with the ApplicationSets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationSets

`func (o *PatchedSecurityZonePolicyRequest) SetApplicationSets(v []BriefApplicationSetRequest)`

SetApplicationSets sets ApplicationSets field to given value.

### HasApplicationSets

`func (o *PatchedSecurityZonePolicyRequest) HasApplicationSets() bool`

HasApplicationSets returns a boolean if a field has been set.

### SetApplicationSetsNil

`func (o *PatchedSecurityZonePolicyRequest) SetApplicationSetsNil(b bool)`

 SetApplicationSetsNil sets the value for ApplicationSets to be an explicit nil

### UnsetApplicationSets
`func (o *PatchedSecurityZonePolicyRequest) UnsetApplicationSets()`

UnsetApplicationSets ensures that no value is present for ApplicationSets, not even an explicit nil
### GetPolicyActions

`func (o *PatchedSecurityZonePolicyRequest) GetPolicyActions() []PatchedSecurityZonePolicyRequestPolicyActionsInner`

GetPolicyActions returns the PolicyActions field if non-nil, zero value otherwise.

### GetPolicyActionsOk

`func (o *PatchedSecurityZonePolicyRequest) GetPolicyActionsOk() (*[]PatchedSecurityZonePolicyRequestPolicyActionsInner, bool)`

GetPolicyActionsOk returns a tuple with the PolicyActions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicyActions

`func (o *PatchedSecurityZonePolicyRequest) SetPolicyActions(v []PatchedSecurityZonePolicyRequestPolicyActionsInner)`

SetPolicyActions sets PolicyActions field to given value.

### HasPolicyActions

`func (o *PatchedSecurityZonePolicyRequest) HasPolicyActions() bool`

HasPolicyActions returns a boolean if a field has been set.

### GetComments

`func (o *PatchedSecurityZonePolicyRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PatchedSecurityZonePolicyRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PatchedSecurityZonePolicyRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PatchedSecurityZonePolicyRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *PatchedSecurityZonePolicyRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PatchedSecurityZonePolicyRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PatchedSecurityZonePolicyRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PatchedSecurityZonePolicyRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *PatchedSecurityZonePolicyRequest) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *PatchedSecurityZonePolicyRequest) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *PatchedSecurityZonePolicyRequest) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *PatchedSecurityZonePolicyRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


