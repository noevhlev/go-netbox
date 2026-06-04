# BriefLicenseAssignment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | **string** |  | [readonly] 
**Id** | **int32** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Vendor** | [**BriefVendor**](BriefVendor.md) |  | 
**License** | [**BriefLicense**](BriefLicense.md) |  | 
**Device** | Pointer to [**NullableBriefDevice**](BriefDevice.md) |  | [optional] 
**VirtualMachine** | Pointer to [**NullableBriefVirtualMachine**](BriefVirtualMachine.md) |  | [optional] 

## Methods

### NewBriefLicenseAssignment

`func NewBriefLicenseAssignment(url string, id int32, display string, vendor BriefVendor, license BriefLicense, ) *BriefLicenseAssignment`

NewBriefLicenseAssignment instantiates a new BriefLicenseAssignment object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefLicenseAssignmentWithDefaults

`func NewBriefLicenseAssignmentWithDefaults() *BriefLicenseAssignment`

NewBriefLicenseAssignmentWithDefaults instantiates a new BriefLicenseAssignment object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUrl

`func (o *BriefLicenseAssignment) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *BriefLicenseAssignment) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *BriefLicenseAssignment) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetId

`func (o *BriefLicenseAssignment) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BriefLicenseAssignment) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BriefLicenseAssignment) SetId(v int32)`

SetId sets Id field to given value.


### GetDisplay

`func (o *BriefLicenseAssignment) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *BriefLicenseAssignment) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *BriefLicenseAssignment) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetVendor

`func (o *BriefLicenseAssignment) GetVendor() BriefVendor`

GetVendor returns the Vendor field if non-nil, zero value otherwise.

### GetVendorOk

`func (o *BriefLicenseAssignment) GetVendorOk() (*BriefVendor, bool)`

GetVendorOk returns a tuple with the Vendor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendor

`func (o *BriefLicenseAssignment) SetVendor(v BriefVendor)`

SetVendor sets Vendor field to given value.


### GetLicense

`func (o *BriefLicenseAssignment) GetLicense() BriefLicense`

GetLicense returns the License field if non-nil, zero value otherwise.

### GetLicenseOk

`func (o *BriefLicenseAssignment) GetLicenseOk() (*BriefLicense, bool)`

GetLicenseOk returns a tuple with the License field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicense

`func (o *BriefLicenseAssignment) SetLicense(v BriefLicense)`

SetLicense sets License field to given value.


### GetDevice

`func (o *BriefLicenseAssignment) GetDevice() BriefDevice`

GetDevice returns the Device field if non-nil, zero value otherwise.

### GetDeviceOk

`func (o *BriefLicenseAssignment) GetDeviceOk() (*BriefDevice, bool)`

GetDeviceOk returns a tuple with the Device field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDevice

`func (o *BriefLicenseAssignment) SetDevice(v BriefDevice)`

SetDevice sets Device field to given value.

### HasDevice

`func (o *BriefLicenseAssignment) HasDevice() bool`

HasDevice returns a boolean if a field has been set.

### SetDeviceNil

`func (o *BriefLicenseAssignment) SetDeviceNil(b bool)`

 SetDeviceNil sets the value for Device to be an explicit nil

### UnsetDevice
`func (o *BriefLicenseAssignment) UnsetDevice()`

UnsetDevice ensures that no value is present for Device, not even an explicit nil
### GetVirtualMachine

`func (o *BriefLicenseAssignment) GetVirtualMachine() BriefVirtualMachine`

GetVirtualMachine returns the VirtualMachine field if non-nil, zero value otherwise.

### GetVirtualMachineOk

`func (o *BriefLicenseAssignment) GetVirtualMachineOk() (*BriefVirtualMachine, bool)`

GetVirtualMachineOk returns a tuple with the VirtualMachine field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVirtualMachine

`func (o *BriefLicenseAssignment) SetVirtualMachine(v BriefVirtualMachine)`

SetVirtualMachine sets VirtualMachine field to given value.

### HasVirtualMachine

`func (o *BriefLicenseAssignment) HasVirtualMachine() bool`

HasVirtualMachine returns a boolean if a field has been set.

### SetVirtualMachineNil

`func (o *BriefLicenseAssignment) SetVirtualMachineNil(b bool)`

 SetVirtualMachineNil sets the value for VirtualMachine to be an explicit nil

### UnsetVirtualMachine
`func (o *BriefLicenseAssignment) UnsetVirtualMachine()`

UnsetVirtualMachine ensures that no value is present for VirtualMachine, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


