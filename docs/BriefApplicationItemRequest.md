# BriefApplicationItemRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Index** | **int32** |  | 
**Protocol** | Pointer to [**[]ApplicationItemProtocolInner**](ApplicationItemProtocolInner.md) |  | [optional] [default to []]
**DestinationPorts** | Pointer to **[]int32** |  | [optional] [default to []]
**SourcePorts** | Pointer to **[]int32** |  | [optional] [default to []]
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewBriefApplicationItemRequest

`func NewBriefApplicationItemRequest(name string, index int32, ) *BriefApplicationItemRequest`

NewBriefApplicationItemRequest instantiates a new BriefApplicationItemRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefApplicationItemRequestWithDefaults

`func NewBriefApplicationItemRequestWithDefaults() *BriefApplicationItemRequest`

NewBriefApplicationItemRequestWithDefaults instantiates a new BriefApplicationItemRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *BriefApplicationItemRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BriefApplicationItemRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BriefApplicationItemRequest) SetName(v string)`

SetName sets Name field to given value.


### GetIndex

`func (o *BriefApplicationItemRequest) GetIndex() int32`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *BriefApplicationItemRequest) GetIndexOk() (*int32, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *BriefApplicationItemRequest) SetIndex(v int32)`

SetIndex sets Index field to given value.


### GetProtocol

`func (o *BriefApplicationItemRequest) GetProtocol() []ApplicationItemProtocolInner`

GetProtocol returns the Protocol field if non-nil, zero value otherwise.

### GetProtocolOk

`func (o *BriefApplicationItemRequest) GetProtocolOk() (*[]ApplicationItemProtocolInner, bool)`

GetProtocolOk returns a tuple with the Protocol field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProtocol

`func (o *BriefApplicationItemRequest) SetProtocol(v []ApplicationItemProtocolInner)`

SetProtocol sets Protocol field to given value.

### HasProtocol

`func (o *BriefApplicationItemRequest) HasProtocol() bool`

HasProtocol returns a boolean if a field has been set.

### GetDestinationPorts

`func (o *BriefApplicationItemRequest) GetDestinationPorts() []int32`

GetDestinationPorts returns the DestinationPorts field if non-nil, zero value otherwise.

### GetDestinationPortsOk

`func (o *BriefApplicationItemRequest) GetDestinationPortsOk() (*[]int32, bool)`

GetDestinationPortsOk returns a tuple with the DestinationPorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationPorts

`func (o *BriefApplicationItemRequest) SetDestinationPorts(v []int32)`

SetDestinationPorts sets DestinationPorts field to given value.

### HasDestinationPorts

`func (o *BriefApplicationItemRequest) HasDestinationPorts() bool`

HasDestinationPorts returns a boolean if a field has been set.

### GetSourcePorts

`func (o *BriefApplicationItemRequest) GetSourcePorts() []int32`

GetSourcePorts returns the SourcePorts field if non-nil, zero value otherwise.

### GetSourcePortsOk

`func (o *BriefApplicationItemRequest) GetSourcePortsOk() (*[]int32, bool)`

GetSourcePortsOk returns a tuple with the SourcePorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePorts

`func (o *BriefApplicationItemRequest) SetSourcePorts(v []int32)`

SetSourcePorts sets SourcePorts field to given value.

### HasSourcePorts

`func (o *BriefApplicationItemRequest) HasSourcePorts() bool`

HasSourcePorts returns a boolean if a field has been set.

### GetDescription

`func (o *BriefApplicationItemRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BriefApplicationItemRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BriefApplicationItemRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BriefApplicationItemRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


