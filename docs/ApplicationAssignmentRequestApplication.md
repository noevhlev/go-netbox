# ApplicationAssignmentRequestApplication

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

### NewApplicationAssignmentRequestApplication

`func NewApplicationAssignmentRequestApplication(name string, ) *ApplicationAssignmentRequestApplication`

NewApplicationAssignmentRequestApplication instantiates a new ApplicationAssignmentRequestApplication object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApplicationAssignmentRequestApplicationWithDefaults

`func NewApplicationAssignmentRequestApplicationWithDefaults() *ApplicationAssignmentRequestApplication`

NewApplicationAssignmentRequestApplicationWithDefaults instantiates a new ApplicationAssignmentRequestApplication object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *ApplicationAssignmentRequestApplication) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *ApplicationAssignmentRequestApplication) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *ApplicationAssignmentRequestApplication) SetName(v string)`

SetName sets Name field to given value.


### GetIdentifier

`func (o *ApplicationAssignmentRequestApplication) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *ApplicationAssignmentRequestApplication) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *ApplicationAssignmentRequestApplication) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *ApplicationAssignmentRequestApplication) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *ApplicationAssignmentRequestApplication) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *ApplicationAssignmentRequestApplication) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetApplicationItems

`func (o *ApplicationAssignmentRequestApplication) GetApplicationItems() []BriefApplicationItemRequest`

GetApplicationItems returns the ApplicationItems field if non-nil, zero value otherwise.

### GetApplicationItemsOk

`func (o *ApplicationAssignmentRequestApplication) GetApplicationItemsOk() (*[]BriefApplicationItemRequest, bool)`

GetApplicationItemsOk returns a tuple with the ApplicationItems field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationItems

`func (o *ApplicationAssignmentRequestApplication) SetApplicationItems(v []BriefApplicationItemRequest)`

SetApplicationItems sets ApplicationItems field to given value.

### HasApplicationItems

`func (o *ApplicationAssignmentRequestApplication) HasApplicationItems() bool`

HasApplicationItems returns a boolean if a field has been set.

### SetApplicationItemsNil

`func (o *ApplicationAssignmentRequestApplication) SetApplicationItemsNil(b bool)`

 SetApplicationItemsNil sets the value for ApplicationItems to be an explicit nil

### UnsetApplicationItems
`func (o *ApplicationAssignmentRequestApplication) UnsetApplicationItems()`

UnsetApplicationItems ensures that no value is present for ApplicationItems, not even an explicit nil
### GetProtocol

`func (o *ApplicationAssignmentRequestApplication) GetProtocol() []ApplicationProtocolInner`

GetProtocol returns the Protocol field if non-nil, zero value otherwise.

### GetProtocolOk

`func (o *ApplicationAssignmentRequestApplication) GetProtocolOk() (*[]ApplicationProtocolInner, bool)`

GetProtocolOk returns a tuple with the Protocol field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProtocol

`func (o *ApplicationAssignmentRequestApplication) SetProtocol(v []ApplicationProtocolInner)`

SetProtocol sets Protocol field to given value.

### HasProtocol

`func (o *ApplicationAssignmentRequestApplication) HasProtocol() bool`

HasProtocol returns a boolean if a field has been set.

### GetDestinationPorts

`func (o *ApplicationAssignmentRequestApplication) GetDestinationPorts() []int32`

GetDestinationPorts returns the DestinationPorts field if non-nil, zero value otherwise.

### GetDestinationPortsOk

`func (o *ApplicationAssignmentRequestApplication) GetDestinationPortsOk() (*[]int32, bool)`

GetDestinationPortsOk returns a tuple with the DestinationPorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationPorts

`func (o *ApplicationAssignmentRequestApplication) SetDestinationPorts(v []int32)`

SetDestinationPorts sets DestinationPorts field to given value.

### HasDestinationPorts

`func (o *ApplicationAssignmentRequestApplication) HasDestinationPorts() bool`

HasDestinationPorts returns a boolean if a field has been set.

### GetSourcePorts

`func (o *ApplicationAssignmentRequestApplication) GetSourcePorts() []int32`

GetSourcePorts returns the SourcePorts field if non-nil, zero value otherwise.

### GetSourcePortsOk

`func (o *ApplicationAssignmentRequestApplication) GetSourcePortsOk() (*[]int32, bool)`

GetSourcePortsOk returns a tuple with the SourcePorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePorts

`func (o *ApplicationAssignmentRequestApplication) SetSourcePorts(v []int32)`

SetSourcePorts sets SourcePorts field to given value.

### HasSourcePorts

`func (o *ApplicationAssignmentRequestApplication) HasSourcePorts() bool`

HasSourcePorts returns a boolean if a field has been set.

### GetDescription

`func (o *ApplicationAssignmentRequestApplication) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *ApplicationAssignmentRequestApplication) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *ApplicationAssignmentRequestApplication) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *ApplicationAssignmentRequestApplication) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


