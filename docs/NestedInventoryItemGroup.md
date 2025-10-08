# NestedInventoryItemGroup

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Url** | **string** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Name** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] 
**Depth** | **int32** |  | [readonly] 

## Methods

### NewNestedInventoryItemGroup

`func NewNestedInventoryItemGroup(id int32, url string, display string, name string, depth int32, ) *NestedInventoryItemGroup`

NewNestedInventoryItemGroup instantiates a new NestedInventoryItemGroup object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewNestedInventoryItemGroupWithDefaults

`func NewNestedInventoryItemGroupWithDefaults() *NestedInventoryItemGroup`

NewNestedInventoryItemGroupWithDefaults instantiates a new NestedInventoryItemGroup object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *NestedInventoryItemGroup) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *NestedInventoryItemGroup) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *NestedInventoryItemGroup) SetId(v int32)`

SetId sets Id field to given value.


### GetUrl

`func (o *NestedInventoryItemGroup) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *NestedInventoryItemGroup) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *NestedInventoryItemGroup) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDisplay

`func (o *NestedInventoryItemGroup) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *NestedInventoryItemGroup) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *NestedInventoryItemGroup) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetName

`func (o *NestedInventoryItemGroup) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *NestedInventoryItemGroup) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *NestedInventoryItemGroup) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *NestedInventoryItemGroup) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *NestedInventoryItemGroup) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *NestedInventoryItemGroup) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *NestedInventoryItemGroup) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetDepth

`func (o *NestedInventoryItemGroup) GetDepth() int32`

GetDepth returns the Depth field if non-nil, zero value otherwise.

### GetDepthOk

`func (o *NestedInventoryItemGroup) GetDepthOk() (*int32, bool)`

GetDepthOk returns a tuple with the Depth field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDepth

`func (o *NestedInventoryItemGroup) SetDepth(v int32)`

SetDepth sets Depth field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


