# BriefSupportSKURequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Manufacturer** | [**BriefDeviceTypeRequestManufacturer**](BriefDeviceTypeRequestManufacturer.md) |  | 
**Sku** | **string** |  | 

## Methods

### NewBriefSupportSKURequest

`func NewBriefSupportSKURequest(manufacturer BriefDeviceTypeRequestManufacturer, sku string, ) *BriefSupportSKURequest`

NewBriefSupportSKURequest instantiates a new BriefSupportSKURequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefSupportSKURequestWithDefaults

`func NewBriefSupportSKURequestWithDefaults() *BriefSupportSKURequest`

NewBriefSupportSKURequestWithDefaults instantiates a new BriefSupportSKURequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetManufacturer

`func (o *BriefSupportSKURequest) GetManufacturer() BriefDeviceTypeRequestManufacturer`

GetManufacturer returns the Manufacturer field if non-nil, zero value otherwise.

### GetManufacturerOk

`func (o *BriefSupportSKURequest) GetManufacturerOk() (*BriefDeviceTypeRequestManufacturer, bool)`

GetManufacturerOk returns a tuple with the Manufacturer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetManufacturer

`func (o *BriefSupportSKURequest) SetManufacturer(v BriefDeviceTypeRequestManufacturer)`

SetManufacturer sets Manufacturer field to given value.


### GetSku

`func (o *BriefSupportSKURequest) GetSku() string`

GetSku returns the Sku field if non-nil, zero value otherwise.

### GetSkuOk

`func (o *BriefSupportSKURequest) GetSkuOk() (*string, bool)`

GetSkuOk returns a tuple with the Sku field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSku

`func (o *BriefSupportSKURequest) SetSku(v string)`

SetSku sets Sku field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


