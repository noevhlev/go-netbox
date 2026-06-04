# PluginsNetboxSecurityApplicationItemsCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Index** | **int32** |  | 
**Protocol** | Pointer to [**[]ApplicationItemProtocolInner**](ApplicationItemProtocolInner.md) |  | [optional] [default to []]
**DestinationPorts** | Pointer to **[]int32** |  | [optional] [default to []]
**SourcePorts** | Pointer to **[]int32** |  | [optional] [default to []]
**Description** | Pointer to **string** |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]map[string]interface{}** |  | [optional] 

## Methods

### NewPluginsNetboxSecurityApplicationItemsCreateRequest

`func NewPluginsNetboxSecurityApplicationItemsCreateRequest(name string, index int32, ) *PluginsNetboxSecurityApplicationItemsCreateRequest`

NewPluginsNetboxSecurityApplicationItemsCreateRequest instantiates a new PluginsNetboxSecurityApplicationItemsCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsNetboxSecurityApplicationItemsCreateRequestWithDefaults

`func NewPluginsNetboxSecurityApplicationItemsCreateRequestWithDefaults() *PluginsNetboxSecurityApplicationItemsCreateRequest`

NewPluginsNetboxSecurityApplicationItemsCreateRequestWithDefaults instantiates a new PluginsNetboxSecurityApplicationItemsCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) SetName(v string)`

SetName sets Name field to given value.


### GetIndex

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) GetIndex() int32`

GetIndex returns the Index field if non-nil, zero value otherwise.

### GetIndexOk

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) GetIndexOk() (*int32, bool)`

GetIndexOk returns a tuple with the Index field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIndex

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) SetIndex(v int32)`

SetIndex sets Index field to given value.


### GetProtocol

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) GetProtocol() []ApplicationItemProtocolInner`

GetProtocol returns the Protocol field if non-nil, zero value otherwise.

### GetProtocolOk

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) GetProtocolOk() (*[]ApplicationItemProtocolInner, bool)`

GetProtocolOk returns a tuple with the Protocol field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProtocol

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) SetProtocol(v []ApplicationItemProtocolInner)`

SetProtocol sets Protocol field to given value.

### HasProtocol

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) HasProtocol() bool`

HasProtocol returns a boolean if a field has been set.

### GetDestinationPorts

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) GetDestinationPorts() []int32`

GetDestinationPorts returns the DestinationPorts field if non-nil, zero value otherwise.

### GetDestinationPortsOk

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) GetDestinationPortsOk() (*[]int32, bool)`

GetDestinationPortsOk returns a tuple with the DestinationPorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationPorts

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) SetDestinationPorts(v []int32)`

SetDestinationPorts sets DestinationPorts field to given value.

### HasDestinationPorts

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) HasDestinationPorts() bool`

HasDestinationPorts returns a boolean if a field has been set.

### GetSourcePorts

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) GetSourcePorts() []int32`

GetSourcePorts returns the SourcePorts field if non-nil, zero value otherwise.

### GetSourcePortsOk

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) GetSourcePortsOk() (*[]int32, bool)`

GetSourcePortsOk returns a tuple with the SourcePorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePorts

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) SetSourcePorts(v []int32)`

SetSourcePorts sets SourcePorts field to given value.

### HasSourcePorts

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) HasSourcePorts() bool`

HasSourcePorts returns a boolean if a field has been set.

### GetDescription

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) GetCustomFields() map[string]map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) GetCustomFieldsOk() (*map[string]map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) SetCustomFields(v map[string]map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *PluginsNetboxSecurityApplicationItemsCreateRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


