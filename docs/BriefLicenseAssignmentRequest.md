# BriefLicenseAssignmentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Vendor** | [**BriefLicenseAssignmentRequestVendor**](BriefLicenseAssignmentRequestVendor.md) |  | 
**License** | [**BriefLicenseAssignmentRequestLicense**](BriefLicenseAssignmentRequestLicense.md) |  | 
**Device** | Pointer to [**NullableAssetRequestDevice**](AssetRequestDevice.md) |  | [optional] 
**VirtualMachine** | Pointer to [**NullableBGPSessionRequestVirtualmachine**](BGPSessionRequestVirtualmachine.md) |  | [optional] 

## Methods

### NewBriefLicenseAssignmentRequest

`func NewBriefLicenseAssignmentRequest(vendor BriefLicenseAssignmentRequestVendor, license BriefLicenseAssignmentRequestLicense, ) *BriefLicenseAssignmentRequest`

NewBriefLicenseAssignmentRequest instantiates a new BriefLicenseAssignmentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefLicenseAssignmentRequestWithDefaults

`func NewBriefLicenseAssignmentRequestWithDefaults() *BriefLicenseAssignmentRequest`

NewBriefLicenseAssignmentRequestWithDefaults instantiates a new BriefLicenseAssignmentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetVendor

`func (o *BriefLicenseAssignmentRequest) GetVendor() BriefLicenseAssignmentRequestVendor`

GetVendor returns the Vendor field if non-nil, zero value otherwise.

### GetVendorOk

`func (o *BriefLicenseAssignmentRequest) GetVendorOk() (*BriefLicenseAssignmentRequestVendor, bool)`

GetVendorOk returns a tuple with the Vendor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendor

`func (o *BriefLicenseAssignmentRequest) SetVendor(v BriefLicenseAssignmentRequestVendor)`

SetVendor sets Vendor field to given value.


### GetLicense

`func (o *BriefLicenseAssignmentRequest) GetLicense() BriefLicenseAssignmentRequestLicense`

GetLicense returns the License field if non-nil, zero value otherwise.

### GetLicenseOk

`func (o *BriefLicenseAssignmentRequest) GetLicenseOk() (*BriefLicenseAssignmentRequestLicense, bool)`

GetLicenseOk returns a tuple with the License field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicense

`func (o *BriefLicenseAssignmentRequest) SetLicense(v BriefLicenseAssignmentRequestLicense)`

SetLicense sets License field to given value.


### GetDevice

`func (o *BriefLicenseAssignmentRequest) GetDevice() AssetRequestDevice`

GetDevice returns the Device field if non-nil, zero value otherwise.

### GetDeviceOk

`func (o *BriefLicenseAssignmentRequest) GetDeviceOk() (*AssetRequestDevice, bool)`

GetDeviceOk returns a tuple with the Device field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDevice

`func (o *BriefLicenseAssignmentRequest) SetDevice(v AssetRequestDevice)`

SetDevice sets Device field to given value.

### HasDevice

`func (o *BriefLicenseAssignmentRequest) HasDevice() bool`

HasDevice returns a boolean if a field has been set.

### SetDeviceNil

`func (o *BriefLicenseAssignmentRequest) SetDeviceNil(b bool)`

 SetDeviceNil sets the value for Device to be an explicit nil

### UnsetDevice
`func (o *BriefLicenseAssignmentRequest) UnsetDevice()`

UnsetDevice ensures that no value is present for Device, not even an explicit nil
### GetVirtualMachine

`func (o *BriefLicenseAssignmentRequest) GetVirtualMachine() BGPSessionRequestVirtualmachine`

GetVirtualMachine returns the VirtualMachine field if non-nil, zero value otherwise.

### GetVirtualMachineOk

`func (o *BriefLicenseAssignmentRequest) GetVirtualMachineOk() (*BGPSessionRequestVirtualmachine, bool)`

GetVirtualMachineOk returns a tuple with the VirtualMachine field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVirtualMachine

`func (o *BriefLicenseAssignmentRequest) SetVirtualMachine(v BGPSessionRequestVirtualmachine)`

SetVirtualMachine sets VirtualMachine field to given value.

### HasVirtualMachine

`func (o *BriefLicenseAssignmentRequest) HasVirtualMachine() bool`

HasVirtualMachine returns a boolean if a field has been set.

### SetVirtualMachineNil

`func (o *BriefLicenseAssignmentRequest) SetVirtualMachineNil(b bool)`

 SetVirtualMachineNil sets the value for VirtualMachine to be an explicit nil

### UnsetVirtualMachine
`func (o *BriefLicenseAssignmentRequest) UnsetVirtualMachine()`

UnsetVirtualMachine ensures that no value is present for VirtualMachine, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


