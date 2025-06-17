# AssetRequestModule

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Device** | [**BriefInterfaceRequestDevice**](BriefInterfaceRequestDevice.md) |  | 
**ModuleBay** | [**NestedModuleBayRequest**](NestedModuleBayRequest.md) |  | 

## Methods

### NewAssetRequestModule

`func NewAssetRequestModule(device BriefInterfaceRequestDevice, moduleBay NestedModuleBayRequest, ) *AssetRequestModule`

NewAssetRequestModule instantiates a new AssetRequestModule object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAssetRequestModuleWithDefaults

`func NewAssetRequestModuleWithDefaults() *AssetRequestModule`

NewAssetRequestModuleWithDefaults instantiates a new AssetRequestModule object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetDevice

`func (o *AssetRequestModule) GetDevice() BriefInterfaceRequestDevice`

GetDevice returns the Device field if non-nil, zero value otherwise.

### GetDeviceOk

`func (o *AssetRequestModule) GetDeviceOk() (*BriefInterfaceRequestDevice, bool)`

GetDeviceOk returns a tuple with the Device field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDevice

`func (o *AssetRequestModule) SetDevice(v BriefInterfaceRequestDevice)`

SetDevice sets Device field to given value.


### GetModuleBay

`func (o *AssetRequestModule) GetModuleBay() NestedModuleBayRequest`

GetModuleBay returns the ModuleBay field if non-nil, zero value otherwise.

### GetModuleBayOk

`func (o *AssetRequestModule) GetModuleBayOk() (*NestedModuleBayRequest, bool)`

GetModuleBayOk returns a tuple with the ModuleBay field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModuleBay

`func (o *AssetRequestModule) SetModuleBay(v NestedModuleBayRequest)`

SetModuleBay sets ModuleBay field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


