# AssetRequestInventoryitemType

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Model** | **string** |  | 
**Slug** | **string** |  | 
**Manufacturer** | [**BriefDeviceTypeRequestManufacturer**](BriefDeviceTypeRequestManufacturer.md) |  | 
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewAssetRequestInventoryitemType

`func NewAssetRequestInventoryitemType(model string, slug string, manufacturer BriefDeviceTypeRequestManufacturer, ) *AssetRequestInventoryitemType`

NewAssetRequestInventoryitemType instantiates a new AssetRequestInventoryitemType object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAssetRequestInventoryitemTypeWithDefaults

`func NewAssetRequestInventoryitemTypeWithDefaults() *AssetRequestInventoryitemType`

NewAssetRequestInventoryitemTypeWithDefaults instantiates a new AssetRequestInventoryitemType object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetModel

`func (o *AssetRequestInventoryitemType) GetModel() string`

GetModel returns the Model field if non-nil, zero value otherwise.

### GetModelOk

`func (o *AssetRequestInventoryitemType) GetModelOk() (*string, bool)`

GetModelOk returns a tuple with the Model field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModel

`func (o *AssetRequestInventoryitemType) SetModel(v string)`

SetModel sets Model field to given value.


### GetSlug

`func (o *AssetRequestInventoryitemType) GetSlug() string`

GetSlug returns the Slug field if non-nil, zero value otherwise.

### GetSlugOk

`func (o *AssetRequestInventoryitemType) GetSlugOk() (*string, bool)`

GetSlugOk returns a tuple with the Slug field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSlug

`func (o *AssetRequestInventoryitemType) SetSlug(v string)`

SetSlug sets Slug field to given value.


### GetManufacturer

`func (o *AssetRequestInventoryitemType) GetManufacturer() BriefDeviceTypeRequestManufacturer`

GetManufacturer returns the Manufacturer field if non-nil, zero value otherwise.

### GetManufacturerOk

`func (o *AssetRequestInventoryitemType) GetManufacturerOk() (*BriefDeviceTypeRequestManufacturer, bool)`

GetManufacturerOk returns a tuple with the Manufacturer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManufacturer

`func (o *AssetRequestInventoryitemType) SetManufacturer(v BriefDeviceTypeRequestManufacturer)`

SetManufacturer sets Manufacturer field to given value.


### GetDescription

`func (o *AssetRequestInventoryitemType) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *AssetRequestInventoryitemType) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *AssetRequestInventoryitemType) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *AssetRequestInventoryitemType) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


