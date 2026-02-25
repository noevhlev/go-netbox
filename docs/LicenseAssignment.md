# LicenseAssignment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | **string** |  | [readonly] 
**Id** | **int32** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Vendor** | [**BriefVendor**](BriefVendor.md) |  | 
**License** | [**BriefLicense**](BriefLicense.md) |  | 
**Device** | Pointer to [**NullableBriefDevice**](BriefDevice.md) |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 

## Methods

### NewLicenseAssignment

`func NewLicenseAssignment(url string, id int32, display string, vendor BriefVendor, license BriefLicense, ) *LicenseAssignment`

NewLicenseAssignment instantiates a new LicenseAssignment object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLicenseAssignmentWithDefaults

`func NewLicenseAssignmentWithDefaults() *LicenseAssignment`

NewLicenseAssignmentWithDefaults instantiates a new LicenseAssignment object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUrl

`func (o *LicenseAssignment) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *LicenseAssignment) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *LicenseAssignment) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetId

`func (o *LicenseAssignment) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *LicenseAssignment) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *LicenseAssignment) SetId(v int32)`

SetId sets Id field to given value.


### GetDisplay

`func (o *LicenseAssignment) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *LicenseAssignment) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *LicenseAssignment) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetVendor

`func (o *LicenseAssignment) GetVendor() BriefVendor`

GetVendor returns the Vendor field if non-nil, zero value otherwise.

### GetVendorOk

`func (o *LicenseAssignment) GetVendorOk() (*BriefVendor, bool)`

GetVendorOk returns a tuple with the Vendor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendor

`func (o *LicenseAssignment) SetVendor(v BriefVendor)`

SetVendor sets Vendor field to given value.


### GetLicense

`func (o *LicenseAssignment) GetLicense() BriefLicense`

GetLicense returns the License field if non-nil, zero value otherwise.

### GetLicenseOk

`func (o *LicenseAssignment) GetLicenseOk() (*BriefLicense, bool)`

GetLicenseOk returns a tuple with the License field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicense

`func (o *LicenseAssignment) SetLicense(v BriefLicense)`

SetLicense sets License field to given value.


### GetDevice

`func (o *LicenseAssignment) GetDevice() BriefDevice`

GetDevice returns the Device field if non-nil, zero value otherwise.

### GetDeviceOk

`func (o *LicenseAssignment) GetDeviceOk() (*BriefDevice, bool)`

GetDeviceOk returns a tuple with the Device field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDevice

`func (o *LicenseAssignment) SetDevice(v BriefDevice)`

SetDevice sets Device field to given value.

### HasDevice

`func (o *LicenseAssignment) HasDevice() bool`

HasDevice returns a boolean if a field has been set.

### SetDeviceNil

`func (o *LicenseAssignment) SetDeviceNil(b bool)`

 SetDeviceNil sets the value for Device to be an explicit nil

### UnsetDevice
`func (o *LicenseAssignment) UnsetDevice()`

UnsetDevice ensures that no value is present for Device, not even an explicit nil
### GetDescription

`func (o *LicenseAssignment) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *LicenseAssignment) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *LicenseAssignment) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *LicenseAssignment) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *LicenseAssignment) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *LicenseAssignment) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *LicenseAssignment) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *LicenseAssignment) HasComments() bool`

HasComments returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


