# BriefApplicationRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Identifier** | Pointer to **NullableString** |  | [optional] 
**ApplicationItems** | Pointer to [**[]BriefApplicationItemRequest**](BriefApplicationItemRequest.md) |  | [optional] 
**Protocol** | Pointer to [**[]ApplicationProtocolInner**](ApplicationProtocolInner.md) |  | [optional] [default to []]
**DestinationPorts** | Pointer to **[]int32** |  | [optional] [default to []]
**SourcePorts** | Pointer to **[]int32** |  | [optional] [default to []]
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewBriefApplicationRequest

`func NewBriefApplicationRequest(name string, ) *BriefApplicationRequest`

NewBriefApplicationRequest instantiates a new BriefApplicationRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefApplicationRequestWithDefaults

`func NewBriefApplicationRequestWithDefaults() *BriefApplicationRequest`

NewBriefApplicationRequestWithDefaults instantiates a new BriefApplicationRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *BriefApplicationRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BriefApplicationRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BriefApplicationRequest) SetName(v string)`

SetName sets Name field to given value.


### GetIdentifier

`func (o *BriefApplicationRequest) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *BriefApplicationRequest) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *BriefApplicationRequest) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *BriefApplicationRequest) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *BriefApplicationRequest) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *BriefApplicationRequest) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetApplicationItems

`func (o *BriefApplicationRequest) GetApplicationItems() []BriefApplicationItemRequest`

GetApplicationItems returns the ApplicationItems field if non-nil, zero value otherwise.

### GetApplicationItemsOk

`func (o *BriefApplicationRequest) GetApplicationItemsOk() (*[]BriefApplicationItemRequest, bool)`

GetApplicationItemsOk returns a tuple with the ApplicationItems field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationItems

`func (o *BriefApplicationRequest) SetApplicationItems(v []BriefApplicationItemRequest)`

SetApplicationItems sets ApplicationItems field to given value.

### HasApplicationItems

`func (o *BriefApplicationRequest) HasApplicationItems() bool`

HasApplicationItems returns a boolean if a field has been set.

### SetApplicationItemsNil

`func (o *BriefApplicationRequest) SetApplicationItemsNil(b bool)`

 SetApplicationItemsNil sets the value for ApplicationItems to be an explicit nil

### UnsetApplicationItems
`func (o *BriefApplicationRequest) UnsetApplicationItems()`

UnsetApplicationItems ensures that no value is present for ApplicationItems, not even an explicit nil
### GetProtocol

`func (o *BriefApplicationRequest) GetProtocol() []ApplicationProtocolInner`

GetProtocol returns the Protocol field if non-nil, zero value otherwise.

### GetProtocolOk

`func (o *BriefApplicationRequest) GetProtocolOk() (*[]ApplicationProtocolInner, bool)`

GetProtocolOk returns a tuple with the Protocol field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProtocol

`func (o *BriefApplicationRequest) SetProtocol(v []ApplicationProtocolInner)`

SetProtocol sets Protocol field to given value.

### HasProtocol

`func (o *BriefApplicationRequest) HasProtocol() bool`

HasProtocol returns a boolean if a field has been set.

### GetDestinationPorts

`func (o *BriefApplicationRequest) GetDestinationPorts() []int32`

GetDestinationPorts returns the DestinationPorts field if non-nil, zero value otherwise.

### GetDestinationPortsOk

`func (o *BriefApplicationRequest) GetDestinationPortsOk() (*[]int32, bool)`

GetDestinationPortsOk returns a tuple with the DestinationPorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationPorts

`func (o *BriefApplicationRequest) SetDestinationPorts(v []int32)`

SetDestinationPorts sets DestinationPorts field to given value.

### HasDestinationPorts

`func (o *BriefApplicationRequest) HasDestinationPorts() bool`

HasDestinationPorts returns a boolean if a field has been set.

### GetSourcePorts

`func (o *BriefApplicationRequest) GetSourcePorts() []int32`

GetSourcePorts returns the SourcePorts field if non-nil, zero value otherwise.

### GetSourcePortsOk

`func (o *BriefApplicationRequest) GetSourcePortsOk() (*[]int32, bool)`

GetSourcePortsOk returns a tuple with the SourcePorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePorts

`func (o *BriefApplicationRequest) SetSourcePorts(v []int32)`

SetSourcePorts sets SourcePorts field to given value.

### HasSourcePorts

`func (o *BriefApplicationRequest) HasSourcePorts() bool`

HasSourcePorts returns a boolean if a field has been set.

### GetDescription

`func (o *BriefApplicationRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BriefApplicationRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BriefApplicationRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BriefApplicationRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


