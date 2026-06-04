# BriefPolicerRequest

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

### NewBriefPolicerRequest

`func NewBriefPolicerRequest(name string, ) *BriefPolicerRequest`

NewBriefPolicerRequest instantiates a new BriefPolicerRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefPolicerRequestWithDefaults

`func NewBriefPolicerRequestWithDefaults() *BriefPolicerRequest`

NewBriefPolicerRequestWithDefaults instantiates a new BriefPolicerRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *BriefPolicerRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BriefPolicerRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BriefPolicerRequest) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *BriefPolicerRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BriefPolicerRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BriefPolicerRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BriefPolicerRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetLogicalInterfacePolicer

`func (o *BriefPolicerRequest) GetLogicalInterfacePolicer() bool`

GetLogicalInterfacePolicer returns the LogicalInterfacePolicer field if non-nil, zero value otherwise.

### GetLogicalInterfacePolicerOk

`func (o *BriefPolicerRequest) GetLogicalInterfacePolicerOk() (*bool, bool)`

GetLogicalInterfacePolicerOk returns a tuple with the LogicalInterfacePolicer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogicalInterfacePolicer

`func (o *BriefPolicerRequest) SetLogicalInterfacePolicer(v bool)`

SetLogicalInterfacePolicer sets LogicalInterfacePolicer field to given value.

### HasLogicalInterfacePolicer

`func (o *BriefPolicerRequest) HasLogicalInterfacePolicer() bool`

HasLogicalInterfacePolicer returns a boolean if a field has been set.

### SetLogicalInterfacePolicerNil

`func (o *BriefPolicerRequest) SetLogicalInterfacePolicerNil(b bool)`

 SetLogicalInterfacePolicerNil sets the value for LogicalInterfacePolicer to be an explicit nil

### UnsetLogicalInterfacePolicer
`func (o *BriefPolicerRequest) UnsetLogicalInterfacePolicer()`

UnsetLogicalInterfacePolicer ensures that no value is present for LogicalInterfacePolicer, not even an explicit nil
### GetPhysicalInterfacePolicer

`func (o *BriefPolicerRequest) GetPhysicalInterfacePolicer() bool`

GetPhysicalInterfacePolicer returns the PhysicalInterfacePolicer field if non-nil, zero value otherwise.

### GetPhysicalInterfacePolicerOk

`func (o *BriefPolicerRequest) GetPhysicalInterfacePolicerOk() (*bool, bool)`

GetPhysicalInterfacePolicerOk returns a tuple with the PhysicalInterfacePolicer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhysicalInterfacePolicer

`func (o *BriefPolicerRequest) SetPhysicalInterfacePolicer(v bool)`

SetPhysicalInterfacePolicer sets PhysicalInterfacePolicer field to given value.

### HasPhysicalInterfacePolicer

`func (o *BriefPolicerRequest) HasPhysicalInterfacePolicer() bool`

HasPhysicalInterfacePolicer returns a boolean if a field has been set.

### SetPhysicalInterfacePolicerNil

`func (o *BriefPolicerRequest) SetPhysicalInterfacePolicerNil(b bool)`

 SetPhysicalInterfacePolicerNil sets the value for PhysicalInterfacePolicer to be an explicit nil

### UnsetPhysicalInterfacePolicer
`func (o *BriefPolicerRequest) UnsetPhysicalInterfacePolicer()`

UnsetPhysicalInterfacePolicer ensures that no value is present for PhysicalInterfacePolicer, not even an explicit nil
### GetBandwidthLimit

`func (o *BriefPolicerRequest) GetBandwidthLimit() int32`

GetBandwidthLimit returns the BandwidthLimit field if non-nil, zero value otherwise.

### GetBandwidthLimitOk

`func (o *BriefPolicerRequest) GetBandwidthLimitOk() (*int32, bool)`

GetBandwidthLimitOk returns a tuple with the BandwidthLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBandwidthLimit

`func (o *BriefPolicerRequest) SetBandwidthLimit(v int32)`

SetBandwidthLimit sets BandwidthLimit field to given value.

### HasBandwidthLimit

`func (o *BriefPolicerRequest) HasBandwidthLimit() bool`

HasBandwidthLimit returns a boolean if a field has been set.

### SetBandwidthLimitNil

`func (o *BriefPolicerRequest) SetBandwidthLimitNil(b bool)`

 SetBandwidthLimitNil sets the value for BandwidthLimit to be an explicit nil

### UnsetBandwidthLimit
`func (o *BriefPolicerRequest) UnsetBandwidthLimit()`

UnsetBandwidthLimit ensures that no value is present for BandwidthLimit, not even an explicit nil
### GetBandwidthPercent

`func (o *BriefPolicerRequest) GetBandwidthPercent() int32`

GetBandwidthPercent returns the BandwidthPercent field if non-nil, zero value otherwise.

### GetBandwidthPercentOk

`func (o *BriefPolicerRequest) GetBandwidthPercentOk() (*int32, bool)`

GetBandwidthPercentOk returns a tuple with the BandwidthPercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBandwidthPercent

`func (o *BriefPolicerRequest) SetBandwidthPercent(v int32)`

SetBandwidthPercent sets BandwidthPercent field to given value.

### HasBandwidthPercent

`func (o *BriefPolicerRequest) HasBandwidthPercent() bool`

HasBandwidthPercent returns a boolean if a field has been set.

### SetBandwidthPercentNil

`func (o *BriefPolicerRequest) SetBandwidthPercentNil(b bool)`

 SetBandwidthPercentNil sets the value for BandwidthPercent to be an explicit nil

### UnsetBandwidthPercent
`func (o *BriefPolicerRequest) UnsetBandwidthPercent()`

UnsetBandwidthPercent ensures that no value is present for BandwidthPercent, not even an explicit nil
### GetBurstSizeLimit

`func (o *BriefPolicerRequest) GetBurstSizeLimit() int32`

GetBurstSizeLimit returns the BurstSizeLimit field if non-nil, zero value otherwise.

### GetBurstSizeLimitOk

`func (o *BriefPolicerRequest) GetBurstSizeLimitOk() (*int32, bool)`

GetBurstSizeLimitOk returns a tuple with the BurstSizeLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBurstSizeLimit

`func (o *BriefPolicerRequest) SetBurstSizeLimit(v int32)`

SetBurstSizeLimit sets BurstSizeLimit field to given value.

### HasBurstSizeLimit

`func (o *BriefPolicerRequest) HasBurstSizeLimit() bool`

HasBurstSizeLimit returns a boolean if a field has been set.

### SetBurstSizeLimitNil

`func (o *BriefPolicerRequest) SetBurstSizeLimitNil(b bool)`

 SetBurstSizeLimitNil sets the value for BurstSizeLimit to be an explicit nil

### UnsetBurstSizeLimit
`func (o *BriefPolicerRequest) UnsetBurstSizeLimit()`

UnsetBurstSizeLimit ensures that no value is present for BurstSizeLimit, not even an explicit nil
### GetLossPriority

`func (o *BriefPolicerRequest) GetLossPriority() BriefPolicerLossPriority`

GetLossPriority returns the LossPriority field if non-nil, zero value otherwise.

### GetLossPriorityOk

`func (o *BriefPolicerRequest) GetLossPriorityOk() (*BriefPolicerLossPriority, bool)`

GetLossPriorityOk returns a tuple with the LossPriority field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLossPriority

`func (o *BriefPolicerRequest) SetLossPriority(v BriefPolicerLossPriority)`

SetLossPriority sets LossPriority field to given value.

### HasLossPriority

`func (o *BriefPolicerRequest) HasLossPriority() bool`

HasLossPriority returns a boolean if a field has been set.

### SetLossPriorityNil

`func (o *BriefPolicerRequest) SetLossPriorityNil(b bool)`

 SetLossPriorityNil sets the value for LossPriority to be an explicit nil

### UnsetLossPriority
`func (o *BriefPolicerRequest) UnsetLossPriority()`

UnsetLossPriority ensures that no value is present for LossPriority, not even an explicit nil
### GetForwardingClass

`func (o *BriefPolicerRequest) GetForwardingClass() BriefPolicerForwardingClass`

GetForwardingClass returns the ForwardingClass field if non-nil, zero value otherwise.

### GetForwardingClassOk

`func (o *BriefPolicerRequest) GetForwardingClassOk() (*BriefPolicerForwardingClass, bool)`

GetForwardingClassOk returns a tuple with the ForwardingClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetForwardingClass

`func (o *BriefPolicerRequest) SetForwardingClass(v BriefPolicerForwardingClass)`

SetForwardingClass sets ForwardingClass field to given value.

### HasForwardingClass

`func (o *BriefPolicerRequest) HasForwardingClass() bool`

HasForwardingClass returns a boolean if a field has been set.

### SetForwardingClassNil

`func (o *BriefPolicerRequest) SetForwardingClassNil(b bool)`

 SetForwardingClassNil sets the value for ForwardingClass to be an explicit nil

### UnsetForwardingClass
`func (o *BriefPolicerRequest) UnsetForwardingClass()`

UnsetForwardingClass ensures that no value is present for ForwardingClass, not even an explicit nil
### GetDiscard

`func (o *BriefPolicerRequest) GetDiscard() bool`

GetDiscard returns the Discard field if non-nil, zero value otherwise.

### GetDiscardOk

`func (o *BriefPolicerRequest) GetDiscardOk() (*bool, bool)`

GetDiscardOk returns a tuple with the Discard field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiscard

`func (o *BriefPolicerRequest) SetDiscard(v bool)`

SetDiscard sets Discard field to given value.

### HasDiscard

`func (o *BriefPolicerRequest) HasDiscard() bool`

HasDiscard returns a boolean if a field has been set.

### SetDiscardNil

`func (o *BriefPolicerRequest) SetDiscardNil(b bool)`

 SetDiscardNil sets the value for Discard to be an explicit nil

### UnsetDiscard
`func (o *BriefPolicerRequest) UnsetDiscard()`

UnsetDiscard ensures that no value is present for Discard, not even an explicit nil
### GetOutOfProfile

`func (o *BriefPolicerRequest) GetOutOfProfile() bool`

GetOutOfProfile returns the OutOfProfile field if non-nil, zero value otherwise.

### GetOutOfProfileOk

`func (o *BriefPolicerRequest) GetOutOfProfileOk() (*bool, bool)`

GetOutOfProfileOk returns a tuple with the OutOfProfile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutOfProfile

`func (o *BriefPolicerRequest) SetOutOfProfile(v bool)`

SetOutOfProfile sets OutOfProfile field to given value.

### HasOutOfProfile

`func (o *BriefPolicerRequest) HasOutOfProfile() bool`

HasOutOfProfile returns a boolean if a field has been set.

### SetOutOfProfileNil

`func (o *BriefPolicerRequest) SetOutOfProfileNil(b bool)`

 SetOutOfProfileNil sets the value for OutOfProfile to be an explicit nil

### UnsetOutOfProfile
`func (o *BriefPolicerRequest) UnsetOutOfProfile()`

UnsetOutOfProfile ensures that no value is present for OutOfProfile, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


