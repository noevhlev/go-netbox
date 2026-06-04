# PatchedPolicerAssignmentRequestPolicer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] 
**LogicalInterfacePolicer** | Pointer to **NullableBool** |  | [optional] 
**PhysicalInterfacePolicer** | Pointer to **NullableBool** |  | [optional] 
**BandwidthLimit** | Pointer to **NullableInt32** |  | [optional] 
**BandwidthPercent** | Pointer to **NullableInt32** |  | [optional] 
**BurstSizeLimit** | Pointer to **NullableInt32** |  | [optional] 
**LossPriority** | Pointer to [**NullableBriefPolicerLossPriority**](BriefPolicerLossPriority.md) |  | [optional] 
**ForwardingClass** | Pointer to [**NullableBriefPolicerForwardingClass**](BriefPolicerForwardingClass.md) |  | [optional] 
**Discard** | Pointer to **NullableBool** |  | [optional] 
**OutOfProfile** | Pointer to **NullableBool** |  | [optional] 

## Methods

### NewPatchedPolicerAssignmentRequestPolicer

`func NewPatchedPolicerAssignmentRequestPolicer(name string, ) *PatchedPolicerAssignmentRequestPolicer`

NewPatchedPolicerAssignmentRequestPolicer instantiates a new PatchedPolicerAssignmentRequestPolicer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedPolicerAssignmentRequestPolicerWithDefaults

`func NewPatchedPolicerAssignmentRequestPolicerWithDefaults() *PatchedPolicerAssignmentRequestPolicer`

NewPatchedPolicerAssignmentRequestPolicerWithDefaults instantiates a new PatchedPolicerAssignmentRequestPolicer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PatchedPolicerAssignmentRequestPolicer) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PatchedPolicerAssignmentRequestPolicer) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PatchedPolicerAssignmentRequestPolicer) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *PatchedPolicerAssignmentRequestPolicer) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PatchedPolicerAssignmentRequestPolicer) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PatchedPolicerAssignmentRequestPolicer) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PatchedPolicerAssignmentRequestPolicer) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetLogicalInterfacePolicer

`func (o *PatchedPolicerAssignmentRequestPolicer) GetLogicalInterfacePolicer() bool`

GetLogicalInterfacePolicer returns the LogicalInterfacePolicer field if non-nil, zero value otherwise.

### GetLogicalInterfacePolicerOk

`func (o *PatchedPolicerAssignmentRequestPolicer) GetLogicalInterfacePolicerOk() (*bool, bool)`

GetLogicalInterfacePolicerOk returns a tuple with the LogicalInterfacePolicer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogicalInterfacePolicer

`func (o *PatchedPolicerAssignmentRequestPolicer) SetLogicalInterfacePolicer(v bool)`

SetLogicalInterfacePolicer sets LogicalInterfacePolicer field to given value.

### HasLogicalInterfacePolicer

`func (o *PatchedPolicerAssignmentRequestPolicer) HasLogicalInterfacePolicer() bool`

HasLogicalInterfacePolicer returns a boolean if a field has been set.

### SetLogicalInterfacePolicerNil

`func (o *PatchedPolicerAssignmentRequestPolicer) SetLogicalInterfacePolicerNil(b bool)`

 SetLogicalInterfacePolicerNil sets the value for LogicalInterfacePolicer to be an explicit nil

### UnsetLogicalInterfacePolicer
`func (o *PatchedPolicerAssignmentRequestPolicer) UnsetLogicalInterfacePolicer()`

UnsetLogicalInterfacePolicer ensures that no value is present for LogicalInterfacePolicer, not even an explicit nil
### GetPhysicalInterfacePolicer

`func (o *PatchedPolicerAssignmentRequestPolicer) GetPhysicalInterfacePolicer() bool`

GetPhysicalInterfacePolicer returns the PhysicalInterfacePolicer field if non-nil, zero value otherwise.

### GetPhysicalInterfacePolicerOk

`func (o *PatchedPolicerAssignmentRequestPolicer) GetPhysicalInterfacePolicerOk() (*bool, bool)`

GetPhysicalInterfacePolicerOk returns a tuple with the PhysicalInterfacePolicer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhysicalInterfacePolicer

`func (o *PatchedPolicerAssignmentRequestPolicer) SetPhysicalInterfacePolicer(v bool)`

SetPhysicalInterfacePolicer sets PhysicalInterfacePolicer field to given value.

### HasPhysicalInterfacePolicer

`func (o *PatchedPolicerAssignmentRequestPolicer) HasPhysicalInterfacePolicer() bool`

HasPhysicalInterfacePolicer returns a boolean if a field has been set.

### SetPhysicalInterfacePolicerNil

`func (o *PatchedPolicerAssignmentRequestPolicer) SetPhysicalInterfacePolicerNil(b bool)`

 SetPhysicalInterfacePolicerNil sets the value for PhysicalInterfacePolicer to be an explicit nil

### UnsetPhysicalInterfacePolicer
`func (o *PatchedPolicerAssignmentRequestPolicer) UnsetPhysicalInterfacePolicer()`

UnsetPhysicalInterfacePolicer ensures that no value is present for PhysicalInterfacePolicer, not even an explicit nil
### GetBandwidthLimit

`func (o *PatchedPolicerAssignmentRequestPolicer) GetBandwidthLimit() int32`

GetBandwidthLimit returns the BandwidthLimit field if non-nil, zero value otherwise.

### GetBandwidthLimitOk

`func (o *PatchedPolicerAssignmentRequestPolicer) GetBandwidthLimitOk() (*int32, bool)`

GetBandwidthLimitOk returns a tuple with the BandwidthLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBandwidthLimit

`func (o *PatchedPolicerAssignmentRequestPolicer) SetBandwidthLimit(v int32)`

SetBandwidthLimit sets BandwidthLimit field to given value.

### HasBandwidthLimit

`func (o *PatchedPolicerAssignmentRequestPolicer) HasBandwidthLimit() bool`

HasBandwidthLimit returns a boolean if a field has been set.

### SetBandwidthLimitNil

`func (o *PatchedPolicerAssignmentRequestPolicer) SetBandwidthLimitNil(b bool)`

 SetBandwidthLimitNil sets the value for BandwidthLimit to be an explicit nil

### UnsetBandwidthLimit
`func (o *PatchedPolicerAssignmentRequestPolicer) UnsetBandwidthLimit()`

UnsetBandwidthLimit ensures that no value is present for BandwidthLimit, not even an explicit nil
### GetBandwidthPercent

`func (o *PatchedPolicerAssignmentRequestPolicer) GetBandwidthPercent() int32`

GetBandwidthPercent returns the BandwidthPercent field if non-nil, zero value otherwise.

### GetBandwidthPercentOk

`func (o *PatchedPolicerAssignmentRequestPolicer) GetBandwidthPercentOk() (*int32, bool)`

GetBandwidthPercentOk returns a tuple with the BandwidthPercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBandwidthPercent

`func (o *PatchedPolicerAssignmentRequestPolicer) SetBandwidthPercent(v int32)`

SetBandwidthPercent sets BandwidthPercent field to given value.

### HasBandwidthPercent

`func (o *PatchedPolicerAssignmentRequestPolicer) HasBandwidthPercent() bool`

HasBandwidthPercent returns a boolean if a field has been set.

### SetBandwidthPercentNil

`func (o *PatchedPolicerAssignmentRequestPolicer) SetBandwidthPercentNil(b bool)`

 SetBandwidthPercentNil sets the value for BandwidthPercent to be an explicit nil

### UnsetBandwidthPercent
`func (o *PatchedPolicerAssignmentRequestPolicer) UnsetBandwidthPercent()`

UnsetBandwidthPercent ensures that no value is present for BandwidthPercent, not even an explicit nil
### GetBurstSizeLimit

`func (o *PatchedPolicerAssignmentRequestPolicer) GetBurstSizeLimit() int32`

GetBurstSizeLimit returns the BurstSizeLimit field if non-nil, zero value otherwise.

### GetBurstSizeLimitOk

`func (o *PatchedPolicerAssignmentRequestPolicer) GetBurstSizeLimitOk() (*int32, bool)`

GetBurstSizeLimitOk returns a tuple with the BurstSizeLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBurstSizeLimit

`func (o *PatchedPolicerAssignmentRequestPolicer) SetBurstSizeLimit(v int32)`

SetBurstSizeLimit sets BurstSizeLimit field to given value.

### HasBurstSizeLimit

`func (o *PatchedPolicerAssignmentRequestPolicer) HasBurstSizeLimit() bool`

HasBurstSizeLimit returns a boolean if a field has been set.

### SetBurstSizeLimitNil

`func (o *PatchedPolicerAssignmentRequestPolicer) SetBurstSizeLimitNil(b bool)`

 SetBurstSizeLimitNil sets the value for BurstSizeLimit to be an explicit nil

### UnsetBurstSizeLimit
`func (o *PatchedPolicerAssignmentRequestPolicer) UnsetBurstSizeLimit()`

UnsetBurstSizeLimit ensures that no value is present for BurstSizeLimit, not even an explicit nil
### GetLossPriority

`func (o *PatchedPolicerAssignmentRequestPolicer) GetLossPriority() BriefPolicerLossPriority`

GetLossPriority returns the LossPriority field if non-nil, zero value otherwise.

### GetLossPriorityOk

`func (o *PatchedPolicerAssignmentRequestPolicer) GetLossPriorityOk() (*BriefPolicerLossPriority, bool)`

GetLossPriorityOk returns a tuple with the LossPriority field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLossPriority

`func (o *PatchedPolicerAssignmentRequestPolicer) SetLossPriority(v BriefPolicerLossPriority)`

SetLossPriority sets LossPriority field to given value.

### HasLossPriority

`func (o *PatchedPolicerAssignmentRequestPolicer) HasLossPriority() bool`

HasLossPriority returns a boolean if a field has been set.

### SetLossPriorityNil

`func (o *PatchedPolicerAssignmentRequestPolicer) SetLossPriorityNil(b bool)`

 SetLossPriorityNil sets the value for LossPriority to be an explicit nil

### UnsetLossPriority
`func (o *PatchedPolicerAssignmentRequestPolicer) UnsetLossPriority()`

UnsetLossPriority ensures that no value is present for LossPriority, not even an explicit nil
### GetForwardingClass

`func (o *PatchedPolicerAssignmentRequestPolicer) GetForwardingClass() BriefPolicerForwardingClass`

GetForwardingClass returns the ForwardingClass field if non-nil, zero value otherwise.

### GetForwardingClassOk

`func (o *PatchedPolicerAssignmentRequestPolicer) GetForwardingClassOk() (*BriefPolicerForwardingClass, bool)`

GetForwardingClassOk returns a tuple with the ForwardingClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetForwardingClass

`func (o *PatchedPolicerAssignmentRequestPolicer) SetForwardingClass(v BriefPolicerForwardingClass)`

SetForwardingClass sets ForwardingClass field to given value.

### HasForwardingClass

`func (o *PatchedPolicerAssignmentRequestPolicer) HasForwardingClass() bool`

HasForwardingClass returns a boolean if a field has been set.

### SetForwardingClassNil

`func (o *PatchedPolicerAssignmentRequestPolicer) SetForwardingClassNil(b bool)`

 SetForwardingClassNil sets the value for ForwardingClass to be an explicit nil

### UnsetForwardingClass
`func (o *PatchedPolicerAssignmentRequestPolicer) UnsetForwardingClass()`

UnsetForwardingClass ensures that no value is present for ForwardingClass, not even an explicit nil
### GetDiscard

`func (o *PatchedPolicerAssignmentRequestPolicer) GetDiscard() bool`

GetDiscard returns the Discard field if non-nil, zero value otherwise.

### GetDiscardOk

`func (o *PatchedPolicerAssignmentRequestPolicer) GetDiscardOk() (*bool, bool)`

GetDiscardOk returns a tuple with the Discard field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiscard

`func (o *PatchedPolicerAssignmentRequestPolicer) SetDiscard(v bool)`

SetDiscard sets Discard field to given value.

### HasDiscard

`func (o *PatchedPolicerAssignmentRequestPolicer) HasDiscard() bool`

HasDiscard returns a boolean if a field has been set.

### SetDiscardNil

`func (o *PatchedPolicerAssignmentRequestPolicer) SetDiscardNil(b bool)`

 SetDiscardNil sets the value for Discard to be an explicit nil

### UnsetDiscard
`func (o *PatchedPolicerAssignmentRequestPolicer) UnsetDiscard()`

UnsetDiscard ensures that no value is present for Discard, not even an explicit nil
### GetOutOfProfile

`func (o *PatchedPolicerAssignmentRequestPolicer) GetOutOfProfile() bool`

GetOutOfProfile returns the OutOfProfile field if non-nil, zero value otherwise.

### GetOutOfProfileOk

`func (o *PatchedPolicerAssignmentRequestPolicer) GetOutOfProfileOk() (*bool, bool)`

GetOutOfProfileOk returns a tuple with the OutOfProfile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutOfProfile

`func (o *PatchedPolicerAssignmentRequestPolicer) SetOutOfProfile(v bool)`

SetOutOfProfile sets OutOfProfile field to given value.

### HasOutOfProfile

`func (o *PatchedPolicerAssignmentRequestPolicer) HasOutOfProfile() bool`

HasOutOfProfile returns a boolean if a field has been set.

### SetOutOfProfileNil

`func (o *PatchedPolicerAssignmentRequestPolicer) SetOutOfProfileNil(b bool)`

 SetOutOfProfileNil sets the value for OutOfProfile to be an explicit nil

### UnsetOutOfProfile
`func (o *PatchedPolicerAssignmentRequestPolicer) UnsetOutOfProfile()`

UnsetOutOfProfile ensures that no value is present for OutOfProfile, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


