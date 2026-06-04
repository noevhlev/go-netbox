# BriefPolicer

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Url** | **string** |  | [readonly] 
**Display** | **string** |  | [readonly] 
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

### NewBriefPolicer

`func NewBriefPolicer(id int32, url string, display string, name string, ) *BriefPolicer`

NewBriefPolicer instantiates a new BriefPolicer object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefPolicerWithDefaults

`func NewBriefPolicerWithDefaults() *BriefPolicer`

NewBriefPolicerWithDefaults instantiates a new BriefPolicer object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *BriefPolicer) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BriefPolicer) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BriefPolicer) SetId(v int32)`

SetId sets Id field to given value.


### GetUrl

`func (o *BriefPolicer) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *BriefPolicer) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *BriefPolicer) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDisplay

`func (o *BriefPolicer) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *BriefPolicer) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *BriefPolicer) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetName

`func (o *BriefPolicer) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BriefPolicer) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BriefPolicer) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *BriefPolicer) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BriefPolicer) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BriefPolicer) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BriefPolicer) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetLogicalInterfacePolicer

`func (o *BriefPolicer) GetLogicalInterfacePolicer() bool`

GetLogicalInterfacePolicer returns the LogicalInterfacePolicer field if non-nil, zero value otherwise.

### GetLogicalInterfacePolicerOk

`func (o *BriefPolicer) GetLogicalInterfacePolicerOk() (*bool, bool)`

GetLogicalInterfacePolicerOk returns a tuple with the LogicalInterfacePolicer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLogicalInterfacePolicer

`func (o *BriefPolicer) SetLogicalInterfacePolicer(v bool)`

SetLogicalInterfacePolicer sets LogicalInterfacePolicer field to given value.

### HasLogicalInterfacePolicer

`func (o *BriefPolicer) HasLogicalInterfacePolicer() bool`

HasLogicalInterfacePolicer returns a boolean if a field has been set.

### SetLogicalInterfacePolicerNil

`func (o *BriefPolicer) SetLogicalInterfacePolicerNil(b bool)`

 SetLogicalInterfacePolicerNil sets the value for LogicalInterfacePolicer to be an explicit nil

### UnsetLogicalInterfacePolicer
`func (o *BriefPolicer) UnsetLogicalInterfacePolicer()`

UnsetLogicalInterfacePolicer ensures that no value is present for LogicalInterfacePolicer, not even an explicit nil
### GetPhysicalInterfacePolicer

`func (o *BriefPolicer) GetPhysicalInterfacePolicer() bool`

GetPhysicalInterfacePolicer returns the PhysicalInterfacePolicer field if non-nil, zero value otherwise.

### GetPhysicalInterfacePolicerOk

`func (o *BriefPolicer) GetPhysicalInterfacePolicerOk() (*bool, bool)`

GetPhysicalInterfacePolicerOk returns a tuple with the PhysicalInterfacePolicer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPhysicalInterfacePolicer

`func (o *BriefPolicer) SetPhysicalInterfacePolicer(v bool)`

SetPhysicalInterfacePolicer sets PhysicalInterfacePolicer field to given value.

### HasPhysicalInterfacePolicer

`func (o *BriefPolicer) HasPhysicalInterfacePolicer() bool`

HasPhysicalInterfacePolicer returns a boolean if a field has been set.

### SetPhysicalInterfacePolicerNil

`func (o *BriefPolicer) SetPhysicalInterfacePolicerNil(b bool)`

 SetPhysicalInterfacePolicerNil sets the value for PhysicalInterfacePolicer to be an explicit nil

### UnsetPhysicalInterfacePolicer
`func (o *BriefPolicer) UnsetPhysicalInterfacePolicer()`

UnsetPhysicalInterfacePolicer ensures that no value is present for PhysicalInterfacePolicer, not even an explicit nil
### GetBandwidthLimit

`func (o *BriefPolicer) GetBandwidthLimit() int32`

GetBandwidthLimit returns the BandwidthLimit field if non-nil, zero value otherwise.

### GetBandwidthLimitOk

`func (o *BriefPolicer) GetBandwidthLimitOk() (*int32, bool)`

GetBandwidthLimitOk returns a tuple with the BandwidthLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBandwidthLimit

`func (o *BriefPolicer) SetBandwidthLimit(v int32)`

SetBandwidthLimit sets BandwidthLimit field to given value.

### HasBandwidthLimit

`func (o *BriefPolicer) HasBandwidthLimit() bool`

HasBandwidthLimit returns a boolean if a field has been set.

### SetBandwidthLimitNil

`func (o *BriefPolicer) SetBandwidthLimitNil(b bool)`

 SetBandwidthLimitNil sets the value for BandwidthLimit to be an explicit nil

### UnsetBandwidthLimit
`func (o *BriefPolicer) UnsetBandwidthLimit()`

UnsetBandwidthLimit ensures that no value is present for BandwidthLimit, not even an explicit nil
### GetBandwidthPercent

`func (o *BriefPolicer) GetBandwidthPercent() int32`

GetBandwidthPercent returns the BandwidthPercent field if non-nil, zero value otherwise.

### GetBandwidthPercentOk

`func (o *BriefPolicer) GetBandwidthPercentOk() (*int32, bool)`

GetBandwidthPercentOk returns a tuple with the BandwidthPercent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBandwidthPercent

`func (o *BriefPolicer) SetBandwidthPercent(v int32)`

SetBandwidthPercent sets BandwidthPercent field to given value.

### HasBandwidthPercent

`func (o *BriefPolicer) HasBandwidthPercent() bool`

HasBandwidthPercent returns a boolean if a field has been set.

### SetBandwidthPercentNil

`func (o *BriefPolicer) SetBandwidthPercentNil(b bool)`

 SetBandwidthPercentNil sets the value for BandwidthPercent to be an explicit nil

### UnsetBandwidthPercent
`func (o *BriefPolicer) UnsetBandwidthPercent()`

UnsetBandwidthPercent ensures that no value is present for BandwidthPercent, not even an explicit nil
### GetBurstSizeLimit

`func (o *BriefPolicer) GetBurstSizeLimit() int32`

GetBurstSizeLimit returns the BurstSizeLimit field if non-nil, zero value otherwise.

### GetBurstSizeLimitOk

`func (o *BriefPolicer) GetBurstSizeLimitOk() (*int32, bool)`

GetBurstSizeLimitOk returns a tuple with the BurstSizeLimit field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBurstSizeLimit

`func (o *BriefPolicer) SetBurstSizeLimit(v int32)`

SetBurstSizeLimit sets BurstSizeLimit field to given value.

### HasBurstSizeLimit

`func (o *BriefPolicer) HasBurstSizeLimit() bool`

HasBurstSizeLimit returns a boolean if a field has been set.

### SetBurstSizeLimitNil

`func (o *BriefPolicer) SetBurstSizeLimitNil(b bool)`

 SetBurstSizeLimitNil sets the value for BurstSizeLimit to be an explicit nil

### UnsetBurstSizeLimit
`func (o *BriefPolicer) UnsetBurstSizeLimit()`

UnsetBurstSizeLimit ensures that no value is present for BurstSizeLimit, not even an explicit nil
### GetLossPriority

`func (o *BriefPolicer) GetLossPriority() BriefPolicerLossPriority`

GetLossPriority returns the LossPriority field if non-nil, zero value otherwise.

### GetLossPriorityOk

`func (o *BriefPolicer) GetLossPriorityOk() (*BriefPolicerLossPriority, bool)`

GetLossPriorityOk returns a tuple with the LossPriority field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLossPriority

`func (o *BriefPolicer) SetLossPriority(v BriefPolicerLossPriority)`

SetLossPriority sets LossPriority field to given value.

### HasLossPriority

`func (o *BriefPolicer) HasLossPriority() bool`

HasLossPriority returns a boolean if a field has been set.

### SetLossPriorityNil

`func (o *BriefPolicer) SetLossPriorityNil(b bool)`

 SetLossPriorityNil sets the value for LossPriority to be an explicit nil

### UnsetLossPriority
`func (o *BriefPolicer) UnsetLossPriority()`

UnsetLossPriority ensures that no value is present for LossPriority, not even an explicit nil
### GetForwardingClass

`func (o *BriefPolicer) GetForwardingClass() BriefPolicerForwardingClass`

GetForwardingClass returns the ForwardingClass field if non-nil, zero value otherwise.

### GetForwardingClassOk

`func (o *BriefPolicer) GetForwardingClassOk() (*BriefPolicerForwardingClass, bool)`

GetForwardingClassOk returns a tuple with the ForwardingClass field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetForwardingClass

`func (o *BriefPolicer) SetForwardingClass(v BriefPolicerForwardingClass)`

SetForwardingClass sets ForwardingClass field to given value.

### HasForwardingClass

`func (o *BriefPolicer) HasForwardingClass() bool`

HasForwardingClass returns a boolean if a field has been set.

### SetForwardingClassNil

`func (o *BriefPolicer) SetForwardingClassNil(b bool)`

 SetForwardingClassNil sets the value for ForwardingClass to be an explicit nil

### UnsetForwardingClass
`func (o *BriefPolicer) UnsetForwardingClass()`

UnsetForwardingClass ensures that no value is present for ForwardingClass, not even an explicit nil
### GetDiscard

`func (o *BriefPolicer) GetDiscard() bool`

GetDiscard returns the Discard field if non-nil, zero value otherwise.

### GetDiscardOk

`func (o *BriefPolicer) GetDiscardOk() (*bool, bool)`

GetDiscardOk returns a tuple with the Discard field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDiscard

`func (o *BriefPolicer) SetDiscard(v bool)`

SetDiscard sets Discard field to given value.

### HasDiscard

`func (o *BriefPolicer) HasDiscard() bool`

HasDiscard returns a boolean if a field has been set.

### SetDiscardNil

`func (o *BriefPolicer) SetDiscardNil(b bool)`

 SetDiscardNil sets the value for Discard to be an explicit nil

### UnsetDiscard
`func (o *BriefPolicer) UnsetDiscard()`

UnsetDiscard ensures that no value is present for Discard, not even an explicit nil
### GetOutOfProfile

`func (o *BriefPolicer) GetOutOfProfile() bool`

GetOutOfProfile returns the OutOfProfile field if non-nil, zero value otherwise.

### GetOutOfProfileOk

`func (o *BriefPolicer) GetOutOfProfileOk() (*bool, bool)`

GetOutOfProfileOk returns a tuple with the OutOfProfile field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOutOfProfile

`func (o *BriefPolicer) SetOutOfProfile(v bool)`

SetOutOfProfile sets OutOfProfile field to given value.

### HasOutOfProfile

`func (o *BriefPolicer) HasOutOfProfile() bool`

HasOutOfProfile returns a boolean if a field has been set.

### SetOutOfProfileNil

`func (o *BriefPolicer) SetOutOfProfileNil(b bool)`

 SetOutOfProfileNil sets the value for OutOfProfile to be an explicit nil

### UnsetOutOfProfile
`func (o *BriefPolicer) UnsetOutOfProfile()`

UnsetOutOfProfile ensures that no value is present for OutOfProfile, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


