# PolicerRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] 
**Tenant** | Pointer to [**NullableASNRangeRequestTenant**](ASNRangeRequestTenant.md) |  | [optional] 
**LogicalInterfacePolicer** | Pointer to **NullableBool** |  | [optional] 
**PhysicalInterfacePolicer** | Pointer to **NullableBool** |  | [optional] 
**BandwidthLimit** | Pointer to **NullableInt32** |  | [optional] 
**BandwidthPercent** | Pointer to **NullableInt32** |  | [optional] 
**BurstSizeLimit** | Pointer to **NullableInt32** |  | [optional] 
**LossPriority** | Pointer to [**NullableBriefPolicerLossPriority**](BriefPolicerLossPriority.md) |  | [optional] 
**ForwardingClass** | Pointer to [**NullableBriefPolicerForwardingClass**](BriefPolicerForwardingClass.md) |  | [optional] 
**Discard** | Pointer to **NullableBool** |  | [optional] 
**OutOfProfile** | Pointer to **NullableBool** |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 

## Methods

### NewPolicerRequest

`func NewPolicerRequest(name string, ) *PolicerRequest`

NewPolicerRequest instantiates a new PolicerRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPolicerRequestWithDefaults

`func NewPolicerRequestWithDefaults() *PolicerRequest`

NewPolicerRequestWithDefaults instantiates a new PolicerRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PolicerRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PolicerRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PolicerRequest) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *PolicerRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PolicerRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PolicerRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PolicerRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetTenant

`func (o *PolicerRequest) GetTenant() ASNRangeRequestTenant`

GetTenant returns the Tenant field if non-nil, zero value otherwise.

### GetTenantOk

`func (o *PolicerRequest) GetTenantOk() (*ASNRangeRequestTenant, bool)`

GetTenantOk returns a tuple with the Tenant field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenant

`func (o *PolicerRequest) SetTenant(v ASNRangeRequestTenant)`

SetTenant sets Tenant field to given value.

### HasTenant

`func (o *PolicerRequest) HasTenant() bool`

HasTenant returns a boolean if a field has been set.

### SetTenantNil

`func (o *PolicerRequest) SetTenantNil(b bool)`

 SetTenantNil sets the value for Tenant to be an explicit nil

### UnsetTenant
`func (o *PolicerRequest) UnsetTenant()`

UnsetTenant ensures that no value is present for Tenant, not even an explicit nil
### GetLogicalInterfacePolicer

`func (o *PolicerRequest) GetLogicalInterfacePolicer() bool`

GetLogicalInterfacePolicer returns the LogicalInterfacePolicer field if non-nil, zero value otherwise.

### GetLogicalInterfacePolicerOk

`func (o *PolicerRequest) GetLogicalInterfacePolicerOk() (*bool, bool)`

GetLogicalInterfacePolicerOk returns a tuple with the LogicalInterfacePolicer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogicalInterfacePolicer

`func (o *PolicerRequest) SetLogicalInterfacePolicer(v bool)`

SetLogicalInterfacePolicer sets LogicalInterfacePolicer field to given value.

### HasLogicalInterfacePolicer

`func (o *PolicerRequest) HasLogicalInterfacePolicer() bool`

HasLogicalInterfacePolicer returns a boolean if a field has been set.

### SetLogicalInterfacePolicerNil

`func (o *PolicerRequest) SetLogicalInterfacePolicerNil(b bool)`

 SetLogicalInterfacePolicerNil sets the value for LogicalInterfacePolicer to be an explicit nil

### UnsetLogicalInterfacePolicer
`func (o *PolicerRequest) UnsetLogicalInterfacePolicer()`

UnsetLogicalInterfacePolicer ensures that no value is present for LogicalInterfacePolicer, not even an explicit nil
### GetPhysicalInterfacePolicer

`func (o *PolicerRequest) GetPhysicalInterfacePolicer() bool`

GetPhysicalInterfacePolicer returns the PhysicalInterfacePolicer field if non-nil, zero value otherwise.

### GetPhysicalInterfacePolicerOk

`func (o *PolicerRequest) GetPhysicalInterfacePolicerOk() (*bool, bool)`

GetPhysicalInterfacePolicerOk returns a tuple with the PhysicalInterfacePolicer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhysicalInterfacePolicer

`func (o *PolicerRequest) SetPhysicalInterfacePolicer(v bool)`

SetPhysicalInterfacePolicer sets PhysicalInterfacePolicer field to given value.

### HasPhysicalInterfacePolicer

`func (o *PolicerRequest) HasPhysicalInterfacePolicer() bool`

HasPhysicalInterfacePolicer returns a boolean if a field has been set.

### SetPhysicalInterfacePolicerNil

`func (o *PolicerRequest) SetPhysicalInterfacePolicerNil(b bool)`

 SetPhysicalInterfacePolicerNil sets the value for PhysicalInterfacePolicer to be an explicit nil

### UnsetPhysicalInterfacePolicer
`func (o *PolicerRequest) UnsetPhysicalInterfacePolicer()`

UnsetPhysicalInterfacePolicer ensures that no value is present for PhysicalInterfacePolicer, not even an explicit nil
### GetBandwidthLimit

`func (o *PolicerRequest) GetBandwidthLimit() int32`

GetBandwidthLimit returns the BandwidthLimit field if non-nil, zero value otherwise.

### GetBandwidthLimitOk

`func (o *PolicerRequest) GetBandwidthLimitOk() (*int32, bool)`

GetBandwidthLimitOk returns a tuple with the BandwidthLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBandwidthLimit

`func (o *PolicerRequest) SetBandwidthLimit(v int32)`

SetBandwidthLimit sets BandwidthLimit field to given value.

### HasBandwidthLimit

`func (o *PolicerRequest) HasBandwidthLimit() bool`

HasBandwidthLimit returns a boolean if a field has been set.

### SetBandwidthLimitNil

`func (o *PolicerRequest) SetBandwidthLimitNil(b bool)`

 SetBandwidthLimitNil sets the value for BandwidthLimit to be an explicit nil

### UnsetBandwidthLimit
`func (o *PolicerRequest) UnsetBandwidthLimit()`

UnsetBandwidthLimit ensures that no value is present for BandwidthLimit, not even an explicit nil
### GetBandwidthPercent

`func (o *PolicerRequest) GetBandwidthPercent() int32`

GetBandwidthPercent returns the BandwidthPercent field if non-nil, zero value otherwise.

### GetBandwidthPercentOk

`func (o *PolicerRequest) GetBandwidthPercentOk() (*int32, bool)`

GetBandwidthPercentOk returns a tuple with the BandwidthPercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBandwidthPercent

`func (o *PolicerRequest) SetBandwidthPercent(v int32)`

SetBandwidthPercent sets BandwidthPercent field to given value.

### HasBandwidthPercent

`func (o *PolicerRequest) HasBandwidthPercent() bool`

HasBandwidthPercent returns a boolean if a field has been set.

### SetBandwidthPercentNil

`func (o *PolicerRequest) SetBandwidthPercentNil(b bool)`

 SetBandwidthPercentNil sets the value for BandwidthPercent to be an explicit nil

### UnsetBandwidthPercent
`func (o *PolicerRequest) UnsetBandwidthPercent()`

UnsetBandwidthPercent ensures that no value is present for BandwidthPercent, not even an explicit nil
### GetBurstSizeLimit

`func (o *PolicerRequest) GetBurstSizeLimit() int32`

GetBurstSizeLimit returns the BurstSizeLimit field if non-nil, zero value otherwise.

### GetBurstSizeLimitOk

`func (o *PolicerRequest) GetBurstSizeLimitOk() (*int32, bool)`

GetBurstSizeLimitOk returns a tuple with the BurstSizeLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBurstSizeLimit

`func (o *PolicerRequest) SetBurstSizeLimit(v int32)`

SetBurstSizeLimit sets BurstSizeLimit field to given value.

### HasBurstSizeLimit

`func (o *PolicerRequest) HasBurstSizeLimit() bool`

HasBurstSizeLimit returns a boolean if a field has been set.

### SetBurstSizeLimitNil

`func (o *PolicerRequest) SetBurstSizeLimitNil(b bool)`

 SetBurstSizeLimitNil sets the value for BurstSizeLimit to be an explicit nil

### UnsetBurstSizeLimit
`func (o *PolicerRequest) UnsetBurstSizeLimit()`

UnsetBurstSizeLimit ensures that no value is present for BurstSizeLimit, not even an explicit nil
### GetLossPriority

`func (o *PolicerRequest) GetLossPriority() BriefPolicerLossPriority`

GetLossPriority returns the LossPriority field if non-nil, zero value otherwise.

### GetLossPriorityOk

`func (o *PolicerRequest) GetLossPriorityOk() (*BriefPolicerLossPriority, bool)`

GetLossPriorityOk returns a tuple with the LossPriority field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLossPriority

`func (o *PolicerRequest) SetLossPriority(v BriefPolicerLossPriority)`

SetLossPriority sets LossPriority field to given value.

### HasLossPriority

`func (o *PolicerRequest) HasLossPriority() bool`

HasLossPriority returns a boolean if a field has been set.

### SetLossPriorityNil

`func (o *PolicerRequest) SetLossPriorityNil(b bool)`

 SetLossPriorityNil sets the value for LossPriority to be an explicit nil

### UnsetLossPriority
`func (o *PolicerRequest) UnsetLossPriority()`

UnsetLossPriority ensures that no value is present for LossPriority, not even an explicit nil
### GetForwardingClass

`func (o *PolicerRequest) GetForwardingClass() BriefPolicerForwardingClass`

GetForwardingClass returns the ForwardingClass field if non-nil, zero value otherwise.

### GetForwardingClassOk

`func (o *PolicerRequest) GetForwardingClassOk() (*BriefPolicerForwardingClass, bool)`

GetForwardingClassOk returns a tuple with the ForwardingClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetForwardingClass

`func (o *PolicerRequest) SetForwardingClass(v BriefPolicerForwardingClass)`

SetForwardingClass sets ForwardingClass field to given value.

### HasForwardingClass

`func (o *PolicerRequest) HasForwardingClass() bool`

HasForwardingClass returns a boolean if a field has been set.

### SetForwardingClassNil

`func (o *PolicerRequest) SetForwardingClassNil(b bool)`

 SetForwardingClassNil sets the value for ForwardingClass to be an explicit nil

### UnsetForwardingClass
`func (o *PolicerRequest) UnsetForwardingClass()`

UnsetForwardingClass ensures that no value is present for ForwardingClass, not even an explicit nil
### GetDiscard

`func (o *PolicerRequest) GetDiscard() bool`

GetDiscard returns the Discard field if non-nil, zero value otherwise.

### GetDiscardOk

`func (o *PolicerRequest) GetDiscardOk() (*bool, bool)`

GetDiscardOk returns a tuple with the Discard field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiscard

`func (o *PolicerRequest) SetDiscard(v bool)`

SetDiscard sets Discard field to given value.

### HasDiscard

`func (o *PolicerRequest) HasDiscard() bool`

HasDiscard returns a boolean if a field has been set.

### SetDiscardNil

`func (o *PolicerRequest) SetDiscardNil(b bool)`

 SetDiscardNil sets the value for Discard to be an explicit nil

### UnsetDiscard
`func (o *PolicerRequest) UnsetDiscard()`

UnsetDiscard ensures that no value is present for Discard, not even an explicit nil
### GetOutOfProfile

`func (o *PolicerRequest) GetOutOfProfile() bool`

GetOutOfProfile returns the OutOfProfile field if non-nil, zero value otherwise.

### GetOutOfProfileOk

`func (o *PolicerRequest) GetOutOfProfileOk() (*bool, bool)`

GetOutOfProfileOk returns a tuple with the OutOfProfile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutOfProfile

`func (o *PolicerRequest) SetOutOfProfile(v bool)`

SetOutOfProfile sets OutOfProfile field to given value.

### HasOutOfProfile

`func (o *PolicerRequest) HasOutOfProfile() bool`

HasOutOfProfile returns a boolean if a field has been set.

### SetOutOfProfileNil

`func (o *PolicerRequest) SetOutOfProfileNil(b bool)`

 SetOutOfProfileNil sets the value for OutOfProfile to be an explicit nil

### UnsetOutOfProfile
`func (o *PolicerRequest) UnsetOutOfProfile()`

UnsetOutOfProfile ensures that no value is present for OutOfProfile, not even an explicit nil
### GetComments

`func (o *PolicerRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PolicerRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PolicerRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PolicerRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *PolicerRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PolicerRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PolicerRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PolicerRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *PolicerRequest) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *PolicerRequest) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *PolicerRequest) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *PolicerRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


