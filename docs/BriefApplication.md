# BriefApplication

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Url** | **string** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Name** | **string** |  | 
**Identifier** | Pointer to **NullableString** |  | [optional] 
**ApplicationItems** | Pointer to [**[]BriefApplicationItem**](BriefApplicationItem.md) |  | [optional] 
**Protocol** | Pointer to [**[]ApplicationProtocolInner**](ApplicationProtocolInner.md) |  | [optional] [default to []]
**DestinationPorts** | Pointer to **[]int32** |  | [optional] [default to []]
**SourcePorts** | Pointer to **[]int32** |  | [optional] [default to []]
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewBriefApplication

`func NewBriefApplication(id int32, url string, display string, name string, ) *BriefApplication`

NewBriefApplication instantiates a new BriefApplication object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefApplicationWithDefaults

`func NewBriefApplicationWithDefaults() *BriefApplication`

NewBriefApplicationWithDefaults instantiates a new BriefApplication object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *BriefApplication) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BriefApplication) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BriefApplication) SetId(v int32)`

SetId sets Id field to given value.


### GetUrl

`func (o *BriefApplication) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *BriefApplication) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *BriefApplication) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDisplay

`func (o *BriefApplication) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *BriefApplication) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *BriefApplication) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetName

`func (o *BriefApplication) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BriefApplication) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BriefApplication) SetName(v string)`

SetName sets Name field to given value.


### GetIdentifier

`func (o *BriefApplication) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *BriefApplication) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *BriefApplication) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *BriefApplication) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *BriefApplication) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *BriefApplication) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetApplicationItems

`func (o *BriefApplication) GetApplicationItems() []BriefApplicationItem`

GetApplicationItems returns the ApplicationItems field if non-nil, zero value otherwise.

### GetApplicationItemsOk

`func (o *BriefApplication) GetApplicationItemsOk() (*[]BriefApplicationItem, bool)`

GetApplicationItemsOk returns a tuple with the ApplicationItems field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationItems

`func (o *BriefApplication) SetApplicationItems(v []BriefApplicationItem)`

SetApplicationItems sets ApplicationItems field to given value.

### HasApplicationItems

`func (o *BriefApplication) HasApplicationItems() bool`

HasApplicationItems returns a boolean if a field has been set.

### SetApplicationItemsNil

`func (o *BriefApplication) SetApplicationItemsNil(b bool)`

 SetApplicationItemsNil sets the value for ApplicationItems to be an explicit nil

### UnsetApplicationItems
`func (o *BriefApplication) UnsetApplicationItems()`

UnsetApplicationItems ensures that no value is present for ApplicationItems, not even an explicit nil
### GetProtocol

`func (o *BriefApplication) GetProtocol() []ApplicationProtocolInner`

GetProtocol returns the Protocol field if non-nil, zero value otherwise.

### GetProtocolOk

`func (o *BriefApplication) GetProtocolOk() (*[]ApplicationProtocolInner, bool)`

GetProtocolOk returns a tuple with the Protocol field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProtocol

`func (o *BriefApplication) SetProtocol(v []ApplicationProtocolInner)`

SetProtocol sets Protocol field to given value.

### HasProtocol

`func (o *BriefApplication) HasProtocol() bool`

HasProtocol returns a boolean if a field has been set.

### GetDestinationPorts

`func (o *BriefApplication) GetDestinationPorts() []int32`

GetDestinationPorts returns the DestinationPorts field if non-nil, zero value otherwise.

### GetDestinationPortsOk

`func (o *BriefApplication) GetDestinationPortsOk() (*[]int32, bool)`

GetDestinationPortsOk returns a tuple with the DestinationPorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationPorts

`func (o *BriefApplication) SetDestinationPorts(v []int32)`

SetDestinationPorts sets DestinationPorts field to given value.

### HasDestinationPorts

`func (o *BriefApplication) HasDestinationPorts() bool`

HasDestinationPorts returns a boolean if a field has been set.

### GetSourcePorts

`func (o *BriefApplication) GetSourcePorts() []int32`

GetSourcePorts returns the SourcePorts field if non-nil, zero value otherwise.

### GetSourcePortsOk

`func (o *BriefApplication) GetSourcePortsOk() (*[]int32, bool)`

GetSourcePortsOk returns a tuple with the SourcePorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePorts

`func (o *BriefApplication) SetSourcePorts(v []int32)`

SetSourcePorts sets SourcePorts field to given value.

### HasSourcePorts

`func (o *BriefApplication) HasSourcePorts() bool`

HasSourcePorts returns a boolean if a field has been set.

### GetDescription

`func (o *BriefApplication) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BriefApplication) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BriefApplication) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BriefApplication) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


