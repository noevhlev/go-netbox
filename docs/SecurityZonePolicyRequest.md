# SecurityZonePolicyRequest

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
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 

## Methods

### NewSecurityZonePolicyRequest

`func NewSecurityZonePolicyRequest(name string, index int32, sourceZone PatchedSecurityZoneAssignmentRequestZone, destinationZone PatchedSecurityZoneAssignmentRequestZone, policyActions []PatchedSecurityZonePolicyRequestPolicyActionsInner, ) *SecurityZonePolicyRequest`

NewSecurityZonePolicyRequest instantiates a new SecurityZonePolicyRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSecurityZonePolicyRequestWithDefaults

`func NewSecurityZonePolicyRequestWithDefaults() *SecurityZonePolicyRequest`

NewSecurityZonePolicyRequestWithDefaults instantiates a new SecurityZonePolicyRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *SecurityZonePolicyRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *SecurityZonePolicyRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *SecurityZonePolicyRequest) SetName(v string)`

SetName sets Name field to given value.


### GetIdentifier

`func (o *SecurityZonePolicyRequest) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *SecurityZonePolicyRequest) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *SecurityZonePolicyRequest) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *SecurityZonePolicyRequest) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *SecurityZonePolicyRequest) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *SecurityZonePolicyRequest) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetIndex

`func (o *SecurityZonePolicyRequest) GetIndex() int32`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *SecurityZonePolicyRequest) GetIndexOk() (*int32, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *SecurityZonePolicyRequest) SetIndex(v int32)`

SetIndex sets Index field to given value.


### GetDescription

`func (o *SecurityZonePolicyRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *SecurityZonePolicyRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *SecurityZonePolicyRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *SecurityZonePolicyRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetSourceZone

`func (o *SecurityZonePolicyRequest) GetSourceZone() PatchedSecurityZoneAssignmentRequestZone`

GetSourceZone returns the SourceZone field if non-nil, zero value otherwise.

### GetSourceZoneOk

`func (o *SecurityZonePolicyRequest) GetSourceZoneOk() (*PatchedSecurityZoneAssignmentRequestZone, bool)`

GetSourceZoneOk returns a tuple with the SourceZone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceZone

`func (o *SecurityZonePolicyRequest) SetSourceZone(v PatchedSecurityZoneAssignmentRequestZone)`

SetSourceZone sets SourceZone field to given value.


### GetSourceAddress

`func (o *SecurityZonePolicyRequest) GetSourceAddress() []BriefAddressListRequest`

GetSourceAddress returns the SourceAddress field if non-nil, zero value otherwise.

### GetSourceAddressOk

`func (o *SecurityZonePolicyRequest) GetSourceAddressOk() (*[]BriefAddressListRequest, bool)`

GetSourceAddressOk returns a tuple with the SourceAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourceAddress

`func (o *SecurityZonePolicyRequest) SetSourceAddress(v []BriefAddressListRequest)`

SetSourceAddress sets SourceAddress field to given value.

### HasSourceAddress

`func (o *SecurityZonePolicyRequest) HasSourceAddress() bool`

HasSourceAddress returns a boolean if a field has been set.

### SetSourceAddressNil

`func (o *SecurityZonePolicyRequest) SetSourceAddressNil(b bool)`

 SetSourceAddressNil sets the value for SourceAddress to be an explicit nil

### UnsetSourceAddress
`func (o *SecurityZonePolicyRequest) UnsetSourceAddress()`

UnsetSourceAddress ensures that no value is present for SourceAddress, not even an explicit nil
### GetDestinationZone

`func (o *SecurityZonePolicyRequest) GetDestinationZone() PatchedSecurityZoneAssignmentRequestZone`

GetDestinationZone returns the DestinationZone field if non-nil, zero value otherwise.

### GetDestinationZoneOk

`func (o *SecurityZonePolicyRequest) GetDestinationZoneOk() (*PatchedSecurityZoneAssignmentRequestZone, bool)`

GetDestinationZoneOk returns a tuple with the DestinationZone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationZone

`func (o *SecurityZonePolicyRequest) SetDestinationZone(v PatchedSecurityZoneAssignmentRequestZone)`

SetDestinationZone sets DestinationZone field to given value.


### GetDestinationAddress

`func (o *SecurityZonePolicyRequest) GetDestinationAddress() []BriefAddressListRequest`

GetDestinationAddress returns the DestinationAddress field if non-nil, zero value otherwise.

### GetDestinationAddressOk

`func (o *SecurityZonePolicyRequest) GetDestinationAddressOk() (*[]BriefAddressListRequest, bool)`

GetDestinationAddressOk returns a tuple with the DestinationAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationAddress

`func (o *SecurityZonePolicyRequest) SetDestinationAddress(v []BriefAddressListRequest)`

SetDestinationAddress sets DestinationAddress field to given value.

### HasDestinationAddress

`func (o *SecurityZonePolicyRequest) HasDestinationAddress() bool`

HasDestinationAddress returns a boolean if a field has been set.

### SetDestinationAddressNil

`func (o *SecurityZonePolicyRequest) SetDestinationAddressNil(b bool)`

 SetDestinationAddressNil sets the value for DestinationAddress to be an explicit nil

### UnsetDestinationAddress
`func (o *SecurityZonePolicyRequest) UnsetDestinationAddress()`

UnsetDestinationAddress ensures that no value is present for DestinationAddress, not even an explicit nil
### GetApplications

`func (o *SecurityZonePolicyRequest) GetApplications() []BriefApplicationRequest`

GetApplications returns the Applications field if non-nil, zero value otherwise.

### GetApplicationsOk

`func (o *SecurityZonePolicyRequest) GetApplicationsOk() (*[]BriefApplicationRequest, bool)`

GetApplicationsOk returns a tuple with the Applications field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplications

`func (o *SecurityZonePolicyRequest) SetApplications(v []BriefApplicationRequest)`

SetApplications sets Applications field to given value.

### HasApplications

`func (o *SecurityZonePolicyRequest) HasApplications() bool`

HasApplications returns a boolean if a field has been set.

### SetApplicationsNil

`func (o *SecurityZonePolicyRequest) SetApplicationsNil(b bool)`

 SetApplicationsNil sets the value for Applications to be an explicit nil

### UnsetApplications
`func (o *SecurityZonePolicyRequest) UnsetApplications()`

UnsetApplications ensures that no value is present for Applications, not even an explicit nil
### GetApplicationSets

`func (o *SecurityZonePolicyRequest) GetApplicationSets() []BriefApplicationSetRequest`

GetApplicationSets returns the ApplicationSets field if non-nil, zero value otherwise.

### GetApplicationSetsOk

`func (o *SecurityZonePolicyRequest) GetApplicationSetsOk() (*[]BriefApplicationSetRequest, bool)`

GetApplicationSetsOk returns a tuple with the ApplicationSets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationSets

`func (o *SecurityZonePolicyRequest) SetApplicationSets(v []BriefApplicationSetRequest)`

SetApplicationSets sets ApplicationSets field to given value.

### HasApplicationSets

`func (o *SecurityZonePolicyRequest) HasApplicationSets() bool`

HasApplicationSets returns a boolean if a field has been set.

### SetApplicationSetsNil

`func (o *SecurityZonePolicyRequest) SetApplicationSetsNil(b bool)`

 SetApplicationSetsNil sets the value for ApplicationSets to be an explicit nil

### UnsetApplicationSets
`func (o *SecurityZonePolicyRequest) UnsetApplicationSets()`

UnsetApplicationSets ensures that no value is present for ApplicationSets, not even an explicit nil
### GetPolicyActions

`func (o *SecurityZonePolicyRequest) GetPolicyActions() []PatchedSecurityZonePolicyRequestPolicyActionsInner`

GetPolicyActions returns the PolicyActions field if non-nil, zero value otherwise.

### GetPolicyActionsOk

`func (o *SecurityZonePolicyRequest) GetPolicyActionsOk() (*[]PatchedSecurityZonePolicyRequestPolicyActionsInner, bool)`

GetPolicyActionsOk returns a tuple with the PolicyActions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicyActions

`func (o *SecurityZonePolicyRequest) SetPolicyActions(v []PatchedSecurityZonePolicyRequestPolicyActionsInner)`

SetPolicyActions sets PolicyActions field to given value.


### GetComments

`func (o *SecurityZonePolicyRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *SecurityZonePolicyRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *SecurityZonePolicyRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *SecurityZonePolicyRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *SecurityZonePolicyRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *SecurityZonePolicyRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *SecurityZonePolicyRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *SecurityZonePolicyRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *SecurityZonePolicyRequest) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *SecurityZonePolicyRequest) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *SecurityZonePolicyRequest) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *SecurityZonePolicyRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


