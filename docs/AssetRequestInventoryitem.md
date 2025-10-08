# AssetRequestInventoryitem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Device** | [**BriefInterfaceRequestDevice**](BriefInterfaceRequestDevice.md) |  | 
**Name** | **string** |  | 
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewAssetRequestInventoryitem

`func NewAssetRequestInventoryitem(device BriefInterfaceRequestDevice, name string, ) *AssetRequestInventoryitem`

NewAssetRequestInventoryitem instantiates a new AssetRequestInventoryitem object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAssetRequestInventoryitemWithDefaults

`func NewAssetRequestInventoryitemWithDefaults() *AssetRequestInventoryitem`

NewAssetRequestInventoryitemWithDefaults instantiates a new AssetRequestInventoryitem object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDevice

`func (o *AssetRequestInventoryitem) GetDevice() BriefInterfaceRequestDevice`

GetDevice returns the Device field if non-nil, zero value otherwise.

### GetDeviceOk

`func (o *AssetRequestInventoryitem) GetDeviceOk() (*BriefInterfaceRequestDevice, bool)`

GetDeviceOk returns a tuple with the Device field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDevice

`func (o *AssetRequestInventoryitem) SetDevice(v BriefInterfaceRequestDevice)`

SetDevice sets Device field to given value.


### GetName

`func (o *AssetRequestInventoryitem) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AssetRequestInventoryitem) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AssetRequestInventoryitem) SetName(v string)`

SetName sets Name field to given value.


### GetDescription

`func (o *AssetRequestInventoryitem) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *AssetRequestInventoryitem) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *AssetRequestInventoryitem) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *AssetRequestInventoryitem) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


