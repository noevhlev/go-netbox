# SupportContractAssignment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | **string** |  | [readonly] 
**Id** | **int32** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Contract** | [**BriefSupportContract**](BriefSupportContract.md) |  | 
**Sku** | Pointer to [**NullableBriefSupportSKU**](BriefSupportSKU.md) |  | [optional] 
**Device** | Pointer to [**NullableBriefDevice**](BriefDevice.md) |  | [optional] 
**Module** | Pointer to [**NullableBriefModule**](BriefModule.md) |  | [optional] 
**VirtualMachine** | Pointer to [**NullableBriefVirtualMachine**](BriefVirtualMachine.md) |  | [optional] 
**License** | Pointer to [**NullableBriefLicenseAssignment**](BriefLicenseAssignment.md) |  | [optional] 
**End** | Pointer to **NullableString** | A unique end date varying from the contract | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTag**](NestedTag.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 

## Methods

### NewSupportContractAssignment

`func NewSupportContractAssignment(url string, id int32, display string, contract BriefSupportContract, ) *SupportContractAssignment`

NewSupportContractAssignment instantiates a new SupportContractAssignment object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSupportContractAssignmentWithDefaults

`func NewSupportContractAssignmentWithDefaults() *SupportContractAssignment`

NewSupportContractAssignmentWithDefaults instantiates a new SupportContractAssignment object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUrl

`func (o *SupportContractAssignment) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *SupportContractAssignment) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *SupportContractAssignment) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetId

`func (o *SupportContractAssignment) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *SupportContractAssignment) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *SupportContractAssignment) SetId(v int32)`

SetId sets Id field to given value.


### GetDisplay

`func (o *SupportContractAssignment) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *SupportContractAssignment) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *SupportContractAssignment) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetContract

`func (o *SupportContractAssignment) GetContract() BriefSupportContract`

GetContract returns the Contract field if non-nil, zero value otherwise.

### GetContractOk

`func (o *SupportContractAssignment) GetContractOk() (*BriefSupportContract, bool)`

GetContractOk returns a tuple with the Contract field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContract

`func (o *SupportContractAssignment) SetContract(v BriefSupportContract)`

SetContract sets Contract field to given value.


### GetSku

`func (o *SupportContractAssignment) GetSku() BriefSupportSKU`

GetSku returns the Sku field if non-nil, zero value otherwise.

### GetSkuOk

`func (o *SupportContractAssignment) GetSkuOk() (*BriefSupportSKU, bool)`

GetSkuOk returns a tuple with the Sku field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSku

`func (o *SupportContractAssignment) SetSku(v BriefSupportSKU)`

SetSku sets Sku field to given value.

### HasSku

`func (o *SupportContractAssignment) HasSku() bool`

HasSku returns a boolean if a field has been set.

### SetSkuNil

`func (o *SupportContractAssignment) SetSkuNil(b bool)`

 SetSkuNil sets the value for Sku to be an explicit nil

### UnsetSku
`func (o *SupportContractAssignment) UnsetSku()`

UnsetSku ensures that no value is present for Sku, not even an explicit nil
### GetDevice

`func (o *SupportContractAssignment) GetDevice() BriefDevice`

GetDevice returns the Device field if non-nil, zero value otherwise.

### GetDeviceOk

`func (o *SupportContractAssignment) GetDeviceOk() (*BriefDevice, bool)`

GetDeviceOk returns a tuple with the Device field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDevice

`func (o *SupportContractAssignment) SetDevice(v BriefDevice)`

SetDevice sets Device field to given value.

### HasDevice

`func (o *SupportContractAssignment) HasDevice() bool`

HasDevice returns a boolean if a field has been set.

### SetDeviceNil

`func (o *SupportContractAssignment) SetDeviceNil(b bool)`

 SetDeviceNil sets the value for Device to be an explicit nil

### UnsetDevice
`func (o *SupportContractAssignment) UnsetDevice()`

UnsetDevice ensures that no value is present for Device, not even an explicit nil
### GetModule

`func (o *SupportContractAssignment) GetModule() BriefModule`

GetModule returns the Module field if non-nil, zero value otherwise.

### GetModuleOk

`func (o *SupportContractAssignment) GetModuleOk() (*BriefModule, bool)`

GetModuleOk returns a tuple with the Module field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModule

`func (o *SupportContractAssignment) SetModule(v BriefModule)`

SetModule sets Module field to given value.

### HasModule

`func (o *SupportContractAssignment) HasModule() bool`

HasModule returns a boolean if a field has been set.

### SetModuleNil

`func (o *SupportContractAssignment) SetModuleNil(b bool)`

 SetModuleNil sets the value for Module to be an explicit nil

### UnsetModule
`func (o *SupportContractAssignment) UnsetModule()`

UnsetModule ensures that no value is present for Module, not even an explicit nil
### GetVirtualMachine

`func (o *SupportContractAssignment) GetVirtualMachine() BriefVirtualMachine`

GetVirtualMachine returns the VirtualMachine field if non-nil, zero value otherwise.

### GetVirtualMachineOk

`func (o *SupportContractAssignment) GetVirtualMachineOk() (*BriefVirtualMachine, bool)`

GetVirtualMachineOk returns a tuple with the VirtualMachine field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVirtualMachine

`func (o *SupportContractAssignment) SetVirtualMachine(v BriefVirtualMachine)`

SetVirtualMachine sets VirtualMachine field to given value.

### HasVirtualMachine

`func (o *SupportContractAssignment) HasVirtualMachine() bool`

HasVirtualMachine returns a boolean if a field has been set.

### SetVirtualMachineNil

`func (o *SupportContractAssignment) SetVirtualMachineNil(b bool)`

 SetVirtualMachineNil sets the value for VirtualMachine to be an explicit nil

### UnsetVirtualMachine
`func (o *SupportContractAssignment) UnsetVirtualMachine()`

UnsetVirtualMachine ensures that no value is present for VirtualMachine, not even an explicit nil
### GetLicense

`func (o *SupportContractAssignment) GetLicense() BriefLicenseAssignment`

GetLicense returns the License field if non-nil, zero value otherwise.

### GetLicenseOk

`func (o *SupportContractAssignment) GetLicenseOk() (*BriefLicenseAssignment, bool)`

GetLicenseOk returns a tuple with the License field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicense

`func (o *SupportContractAssignment) SetLicense(v BriefLicenseAssignment)`

SetLicense sets License field to given value.

### HasLicense

`func (o *SupportContractAssignment) HasLicense() bool`

HasLicense returns a boolean if a field has been set.

### SetLicenseNil

`func (o *SupportContractAssignment) SetLicenseNil(b bool)`

 SetLicenseNil sets the value for License to be an explicit nil

### UnsetLicense
`func (o *SupportContractAssignment) UnsetLicense()`

UnsetLicense ensures that no value is present for License, not even an explicit nil
### GetEnd

`func (o *SupportContractAssignment) GetEnd() string`

GetEnd returns the End field if non-nil, zero value otherwise.

### GetEndOk

`func (o *SupportContractAssignment) GetEndOk() (*string, bool)`

GetEndOk returns a tuple with the End field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnd

`func (o *SupportContractAssignment) SetEnd(v string)`

SetEnd sets End field to given value.

### HasEnd

`func (o *SupportContractAssignment) HasEnd() bool`

HasEnd returns a boolean if a field has been set.

### SetEndNil

`func (o *SupportContractAssignment) SetEndNil(b bool)`

 SetEndNil sets the value for End to be an explicit nil

### UnsetEnd
`func (o *SupportContractAssignment) UnsetEnd()`

UnsetEnd ensures that no value is present for End, not even an explicit nil
### GetDescription

`func (o *SupportContractAssignment) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *SupportContractAssignment) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *SupportContractAssignment) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *SupportContractAssignment) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *SupportContractAssignment) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *SupportContractAssignment) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *SupportContractAssignment) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *SupportContractAssignment) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *SupportContractAssignment) GetTags() []NestedTag`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *SupportContractAssignment) GetTagsOk() (*[]NestedTag, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *SupportContractAssignment) SetTags(v []NestedTag)`

SetTags sets Tags field to given value.

### HasTags

`func (o *SupportContractAssignment) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *SupportContractAssignment) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *SupportContractAssignment) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *SupportContractAssignment) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *SupportContractAssignment) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


