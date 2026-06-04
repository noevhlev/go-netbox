# NatRuleRequestSourcePool

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**PoolType** | Pointer to [**BriefNatPoolPoolType**](BriefNatPoolPoolType.md) |  | [optional] 
**Status** | Pointer to [**BriefNatPoolStatus**](BriefNatPoolStatus.md) |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewNatRuleRequestSourcePool

`func NewNatRuleRequestSourcePool(name string, ) *NatRuleRequestSourcePool`

NewNatRuleRequestSourcePool instantiates a new NatRuleRequestSourcePool object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNatRuleRequestSourcePoolWithDefaults

`func NewNatRuleRequestSourcePoolWithDefaults() *NatRuleRequestSourcePool`

NewNatRuleRequestSourcePoolWithDefaults instantiates a new NatRuleRequestSourcePool object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *NatRuleRequestSourcePool) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *NatRuleRequestSourcePool) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *NatRuleRequestSourcePool) SetName(v string)`

SetName sets Name field to given value.


### GetPoolType

`func (o *NatRuleRequestSourcePool) GetPoolType() BriefNatPoolPoolType`

GetPoolType returns the PoolType field if non-nil, zero value otherwise.

### GetPoolTypeOk

`func (o *NatRuleRequestSourcePool) GetPoolTypeOk() (*BriefNatPoolPoolType, bool)`

GetPoolTypeOk returns a tuple with the PoolType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPoolType

`func (o *NatRuleRequestSourcePool) SetPoolType(v BriefNatPoolPoolType)`

SetPoolType sets PoolType field to given value.

### HasPoolType

`func (o *NatRuleRequestSourcePool) HasPoolType() bool`

HasPoolType returns a boolean if a field has been set.

### GetStatus

`func (o *NatRuleRequestSourcePool) GetStatus() BriefNatPoolStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *NatRuleRequestSourcePool) GetStatusOk() (*BriefNatPoolStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *NatRuleRequestSourcePool) SetStatus(v BriefNatPoolStatus)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *NatRuleRequestSourcePool) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetDescription

`func (o *NatRuleRequestSourcePool) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *NatRuleRequestSourcePool) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *NatRuleRequestSourcePool) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *NatRuleRequestSourcePool) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


