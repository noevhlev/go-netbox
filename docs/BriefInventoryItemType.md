# BriefInventoryItemType

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Url** | **string** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Model** | **string** |  | 
**Slug** | **string** |  | 
**Manufacturer** | [**BriefManufacturer**](BriefManufacturer.md) |  | 
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewBriefInventoryItemType

`func NewBriefInventoryItemType(id int32, url string, display string, model string, slug string, manufacturer BriefManufacturer, ) *BriefInventoryItemType`

NewBriefInventoryItemType instantiates a new BriefInventoryItemType object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefInventoryItemTypeWithDefaults

`func NewBriefInventoryItemTypeWithDefaults() *BriefInventoryItemType`

NewBriefInventoryItemTypeWithDefaults instantiates a new BriefInventoryItemType object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *BriefInventoryItemType) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BriefInventoryItemType) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BriefInventoryItemType) SetId(v int32)`

SetId sets Id field to given value.


### GetUrl

`func (o *BriefInventoryItemType) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *BriefInventoryItemType) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *BriefInventoryItemType) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDisplay

`func (o *BriefInventoryItemType) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *BriefInventoryItemType) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *BriefInventoryItemType) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetModel

`func (o *BriefInventoryItemType) GetModel() string`

GetModel returns the Model field if non-nil, zero value otherwise.

### GetModelOk

`func (o *BriefInventoryItemType) GetModelOk() (*string, bool)`

GetModelOk returns a tuple with the Model field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModel

`func (o *BriefInventoryItemType) SetModel(v string)`

SetModel sets Model field to given value.


### GetSlug

`func (o *BriefInventoryItemType) GetSlug() string`

GetSlug returns the Slug field if non-nil, zero value otherwise.

### GetSlugOk

`func (o *BriefInventoryItemType) GetSlugOk() (*string, bool)`

GetSlugOk returns a tuple with the Slug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlug

`func (o *BriefInventoryItemType) SetSlug(v string)`

SetSlug sets Slug field to given value.


### GetManufacturer

`func (o *BriefInventoryItemType) GetManufacturer() BriefManufacturer`

GetManufacturer returns the Manufacturer field if non-nil, zero value otherwise.

### GetManufacturerOk

`func (o *BriefInventoryItemType) GetManufacturerOk() (*BriefManufacturer, bool)`

GetManufacturerOk returns a tuple with the Manufacturer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManufacturer

`func (o *BriefInventoryItemType) SetManufacturer(v BriefManufacturer)`

SetManufacturer sets Manufacturer field to given value.


### GetDescription

`func (o *BriefInventoryItemType) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BriefInventoryItemType) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BriefInventoryItemType) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BriefInventoryItemType) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


