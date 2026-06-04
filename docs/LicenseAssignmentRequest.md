# LicenseAssignmentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Vendor** | [**BriefLicenseAssignmentRequestVendor**](BriefLicenseAssignmentRequestVendor.md) |  | 
**License** | [**BriefLicenseAssignmentRequestLicense**](BriefLicenseAssignmentRequestLicense.md) |  | 
**Device** | Pointer to [**NullableAssetRequestDevice**](AssetRequestDevice.md) |  | [optional] 
**VirtualMachine** | Pointer to [**NullableBGPSessionRequestVirtualmachine**](BGPSessionRequestVirtualmachine.md) |  | [optional] 
**Quantity** | Pointer to **NullableInt32** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 

## Methods

### NewLicenseAssignmentRequest

`func NewLicenseAssignmentRequest(vendor BriefLicenseAssignmentRequestVendor, license BriefLicenseAssignmentRequestLicense, ) *LicenseAssignmentRequest`

NewLicenseAssignmentRequest instantiates a new LicenseAssignmentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLicenseAssignmentRequestWithDefaults

`func NewLicenseAssignmentRequestWithDefaults() *LicenseAssignmentRequest`

NewLicenseAssignmentRequestWithDefaults instantiates a new LicenseAssignmentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetVendor

`func (o *LicenseAssignmentRequest) GetVendor() BriefLicenseAssignmentRequestVendor`

GetVendor returns the Vendor field if non-nil, zero value otherwise.

### GetVendorOk

`func (o *LicenseAssignmentRequest) GetVendorOk() (*BriefLicenseAssignmentRequestVendor, bool)`

GetVendorOk returns a tuple with the Vendor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendor

`func (o *LicenseAssignmentRequest) SetVendor(v BriefLicenseAssignmentRequestVendor)`

SetVendor sets Vendor field to given value.


### GetLicense

`func (o *LicenseAssignmentRequest) GetLicense() BriefLicenseAssignmentRequestLicense`

GetLicense returns the License field if non-nil, zero value otherwise.

### GetLicenseOk

`func (o *LicenseAssignmentRequest) GetLicenseOk() (*BriefLicenseAssignmentRequestLicense, bool)`

GetLicenseOk returns a tuple with the License field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicense

`func (o *LicenseAssignmentRequest) SetLicense(v BriefLicenseAssignmentRequestLicense)`

SetLicense sets License field to given value.


### GetDevice

`func (o *LicenseAssignmentRequest) GetDevice() AssetRequestDevice`

GetDevice returns the Device field if non-nil, zero value otherwise.

### GetDeviceOk

`func (o *LicenseAssignmentRequest) GetDeviceOk() (*AssetRequestDevice, bool)`

GetDeviceOk returns a tuple with the Device field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDevice

`func (o *LicenseAssignmentRequest) SetDevice(v AssetRequestDevice)`

SetDevice sets Device field to given value.

### HasDevice

`func (o *LicenseAssignmentRequest) HasDevice() bool`

HasDevice returns a boolean if a field has been set.

### SetDeviceNil

`func (o *LicenseAssignmentRequest) SetDeviceNil(b bool)`

 SetDeviceNil sets the value for Device to be an explicit nil

### UnsetDevice
`func (o *LicenseAssignmentRequest) UnsetDevice()`

UnsetDevice ensures that no value is present for Device, not even an explicit nil
### GetVirtualMachine

`func (o *LicenseAssignmentRequest) GetVirtualMachine() BGPSessionRequestVirtualmachine`

GetVirtualMachine returns the VirtualMachine field if non-nil, zero value otherwise.

### GetVirtualMachineOk

`func (o *LicenseAssignmentRequest) GetVirtualMachineOk() (*BGPSessionRequestVirtualmachine, bool)`

GetVirtualMachineOk returns a tuple with the VirtualMachine field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVirtualMachine

`func (o *LicenseAssignmentRequest) SetVirtualMachine(v BGPSessionRequestVirtualmachine)`

SetVirtualMachine sets VirtualMachine field to given value.

### HasVirtualMachine

`func (o *LicenseAssignmentRequest) HasVirtualMachine() bool`

HasVirtualMachine returns a boolean if a field has been set.

### SetVirtualMachineNil

`func (o *LicenseAssignmentRequest) SetVirtualMachineNil(b bool)`

 SetVirtualMachineNil sets the value for VirtualMachine to be an explicit nil

### UnsetVirtualMachine
`func (o *LicenseAssignmentRequest) UnsetVirtualMachine()`

UnsetVirtualMachine ensures that no value is present for VirtualMachine, not even an explicit nil
### GetQuantity

`func (o *LicenseAssignmentRequest) GetQuantity() int32`

GetQuantity returns the Quantity field if non-nil, zero value otherwise.

### GetQuantityOk

`func (o *LicenseAssignmentRequest) GetQuantityOk() (*int32, bool)`

GetQuantityOk returns a tuple with the Quantity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQuantity

`func (o *LicenseAssignmentRequest) SetQuantity(v int32)`

SetQuantity sets Quantity field to given value.

### HasQuantity

`func (o *LicenseAssignmentRequest) HasQuantity() bool`

HasQuantity returns a boolean if a field has been set.

### SetQuantityNil

`func (o *LicenseAssignmentRequest) SetQuantityNil(b bool)`

 SetQuantityNil sets the value for Quantity to be an explicit nil

### UnsetQuantity
`func (o *LicenseAssignmentRequest) UnsetQuantity()`

UnsetQuantity ensures that no value is present for Quantity, not even an explicit nil
### GetDescription

`func (o *LicenseAssignmentRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *LicenseAssignmentRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *LicenseAssignmentRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *LicenseAssignmentRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *LicenseAssignmentRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *LicenseAssignmentRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *LicenseAssignmentRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *LicenseAssignmentRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *LicenseAssignmentRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *LicenseAssignmentRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *LicenseAssignmentRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *LicenseAssignmentRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *LicenseAssignmentRequest) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *LicenseAssignmentRequest) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *LicenseAssignmentRequest) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *LicenseAssignmentRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


