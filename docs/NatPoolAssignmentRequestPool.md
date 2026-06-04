# NatPoolAssignmentRequestPool

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**PoolType** | Pointer to [**BriefNatPoolPoolType**](BriefNatPoolPoolType.md) |  | [optional] 
**Status** | Pointer to [**BriefNatPoolStatus**](BriefNatPoolStatus.md) |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewNatPoolAssignmentRequestPool

`func NewNatPoolAssignmentRequestPool(name string, ) *NatPoolAssignmentRequestPool`

NewNatPoolAssignmentRequestPool instantiates a new NatPoolAssignmentRequestPool object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNatPoolAssignmentRequestPoolWithDefaults

`func NewNatPoolAssignmentRequestPoolWithDefaults() *NatPoolAssignmentRequestPool`

NewNatPoolAssignmentRequestPoolWithDefaults instantiates a new NatPoolAssignmentRequestPool object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *NatPoolAssignmentRequestPool) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *NatPoolAssignmentRequestPool) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *NatPoolAssignmentRequestPool) SetName(v string)`

SetName sets Name field to given value.


### GetPoolType

`func (o *NatPoolAssignmentRequestPool) GetPoolType() BriefNatPoolPoolType`

GetPoolType returns the PoolType field if non-nil, zero value otherwise.

### GetPoolTypeOk

`func (o *NatPoolAssignmentRequestPool) GetPoolTypeOk() (*BriefNatPoolPoolType, bool)`

GetPoolTypeOk returns a tuple with the PoolType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPoolType

`func (o *NatPoolAssignmentRequestPool) SetPoolType(v BriefNatPoolPoolType)`

SetPoolType sets PoolType field to given value.

### HasPoolType

`func (o *NatPoolAssignmentRequestPool) HasPoolType() bool`

HasPoolType returns a boolean if a field has been set.

### GetStatus

`func (o *NatPoolAssignmentRequestPool) GetStatus() BriefNatPoolStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *NatPoolAssignmentRequestPool) GetStatusOk() (*BriefNatPoolStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *NatPoolAssignmentRequestPool) SetStatus(v BriefNatPoolStatus)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *NatPoolAssignmentRequestPool) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetDescription

`func (o *NatPoolAssignmentRequestPool) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *NatPoolAssignmentRequestPool) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *NatPoolAssignmentRequestPool) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *NatPoolAssignmentRequestPool) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


