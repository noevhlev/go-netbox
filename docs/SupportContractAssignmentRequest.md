# SupportContractAssignmentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Contract** | [**PatchedSupportContractAssignmentRequestContract**](PatchedSupportContractAssignmentRequestContract.md) |  | 
**Sku** | Pointer to [**NullablePatchedSupportContractAssignmentRequestSku**](PatchedSupportContractAssignmentRequestSku.md) |  | [optional] 
**Device** | Pointer to [**NullableAssetRequestDevice**](AssetRequestDevice.md) |  | [optional] 
**Module** | Pointer to [**NullableAssetRequestModule**](AssetRequestModule.md) |  | [optional] 
**VirtualMachine** | Pointer to [**NullableBGPSessionRequestVirtualmachine**](BGPSessionRequestVirtualmachine.md) |  | [optional] 
**License** | Pointer to [**NullablePatchedSupportContractAssignmentRequestLicense**](PatchedSupportContractAssignmentRequestLicense.md) |  | [optional] 
**End** | Pointer to **NullableString** | A unique end date varying from the contract | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 

## Methods

### NewSupportContractAssignmentRequest

`func NewSupportContractAssignmentRequest(contract PatchedSupportContractAssignmentRequestContract, ) *SupportContractAssignmentRequest`

NewSupportContractAssignmentRequest instantiates a new SupportContractAssignmentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSupportContractAssignmentRequestWithDefaults

`func NewSupportContractAssignmentRequestWithDefaults() *SupportContractAssignmentRequest`

NewSupportContractAssignmentRequestWithDefaults instantiates a new SupportContractAssignmentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContract

`func (o *SupportContractAssignmentRequest) GetContract() PatchedSupportContractAssignmentRequestContract`

GetContract returns the Contract field if non-nil, zero value otherwise.

### GetContractOk

`func (o *SupportContractAssignmentRequest) GetContractOk() (*PatchedSupportContractAssignmentRequestContract, bool)`

GetContractOk returns a tuple with the Contract field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContract

`func (o *SupportContractAssignmentRequest) SetContract(v PatchedSupportContractAssignmentRequestContract)`

SetContract sets Contract field to given value.


### GetSku

`func (o *SupportContractAssignmentRequest) GetSku() PatchedSupportContractAssignmentRequestSku`

GetSku returns the Sku field if non-nil, zero value otherwise.

### GetSkuOk

`func (o *SupportContractAssignmentRequest) GetSkuOk() (*PatchedSupportContractAssignmentRequestSku, bool)`

GetSkuOk returns a tuple with the Sku field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSku

`func (o *SupportContractAssignmentRequest) SetSku(v PatchedSupportContractAssignmentRequestSku)`

SetSku sets Sku field to given value.

### HasSku

`func (o *SupportContractAssignmentRequest) HasSku() bool`

HasSku returns a boolean if a field has been set.

### SetSkuNil

`func (o *SupportContractAssignmentRequest) SetSkuNil(b bool)`

 SetSkuNil sets the value for Sku to be an explicit nil

### UnsetSku
`func (o *SupportContractAssignmentRequest) UnsetSku()`

UnsetSku ensures that no value is present for Sku, not even an explicit nil
### GetDevice

`func (o *SupportContractAssignmentRequest) GetDevice() AssetRequestDevice`

GetDevice returns the Device field if non-nil, zero value otherwise.

### GetDeviceOk

`func (o *SupportContractAssignmentRequest) GetDeviceOk() (*AssetRequestDevice, bool)`

GetDeviceOk returns a tuple with the Device field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDevice

`func (o *SupportContractAssignmentRequest) SetDevice(v AssetRequestDevice)`

SetDevice sets Device field to given value.

### HasDevice

`func (o *SupportContractAssignmentRequest) HasDevice() bool`

HasDevice returns a boolean if a field has been set.

### SetDeviceNil

`func (o *SupportContractAssignmentRequest) SetDeviceNil(b bool)`

 SetDeviceNil sets the value for Device to be an explicit nil

### UnsetDevice
`func (o *SupportContractAssignmentRequest) UnsetDevice()`

UnsetDevice ensures that no value is present for Device, not even an explicit nil
### GetModule

`func (o *SupportContractAssignmentRequest) GetModule() AssetRequestModule`

GetModule returns the Module field if non-nil, zero value otherwise.

### GetModuleOk

`func (o *SupportContractAssignmentRequest) GetModuleOk() (*AssetRequestModule, bool)`

GetModuleOk returns a tuple with the Module field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModule

`func (o *SupportContractAssignmentRequest) SetModule(v AssetRequestModule)`

SetModule sets Module field to given value.

### HasModule

`func (o *SupportContractAssignmentRequest) HasModule() bool`

HasModule returns a boolean if a field has been set.

### SetModuleNil

`func (o *SupportContractAssignmentRequest) SetModuleNil(b bool)`

 SetModuleNil sets the value for Module to be an explicit nil

### UnsetModule
`func (o *SupportContractAssignmentRequest) UnsetModule()`

UnsetModule ensures that no value is present for Module, not even an explicit nil
### GetVirtualMachine

`func (o *SupportContractAssignmentRequest) GetVirtualMachine() BGPSessionRequestVirtualmachine`

GetVirtualMachine returns the VirtualMachine field if non-nil, zero value otherwise.

### GetVirtualMachineOk

`func (o *SupportContractAssignmentRequest) GetVirtualMachineOk() (*BGPSessionRequestVirtualmachine, bool)`

GetVirtualMachineOk returns a tuple with the VirtualMachine field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVirtualMachine

`func (o *SupportContractAssignmentRequest) SetVirtualMachine(v BGPSessionRequestVirtualmachine)`

SetVirtualMachine sets VirtualMachine field to given value.

### HasVirtualMachine

`func (o *SupportContractAssignmentRequest) HasVirtualMachine() bool`

HasVirtualMachine returns a boolean if a field has been set.

### SetVirtualMachineNil

`func (o *SupportContractAssignmentRequest) SetVirtualMachineNil(b bool)`

 SetVirtualMachineNil sets the value for VirtualMachine to be an explicit nil

### UnsetVirtualMachine
`func (o *SupportContractAssignmentRequest) UnsetVirtualMachine()`

UnsetVirtualMachine ensures that no value is present for VirtualMachine, not even an explicit nil
### GetLicense

`func (o *SupportContractAssignmentRequest) GetLicense() PatchedSupportContractAssignmentRequestLicense`

GetLicense returns the License field if non-nil, zero value otherwise.

### GetLicenseOk

`func (o *SupportContractAssignmentRequest) GetLicenseOk() (*PatchedSupportContractAssignmentRequestLicense, bool)`

GetLicenseOk returns a tuple with the License field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicense

`func (o *SupportContractAssignmentRequest) SetLicense(v PatchedSupportContractAssignmentRequestLicense)`

SetLicense sets License field to given value.

### HasLicense

`func (o *SupportContractAssignmentRequest) HasLicense() bool`

HasLicense returns a boolean if a field has been set.

### SetLicenseNil

`func (o *SupportContractAssignmentRequest) SetLicenseNil(b bool)`

 SetLicenseNil sets the value for License to be an explicit nil

### UnsetLicense
`func (o *SupportContractAssignmentRequest) UnsetLicense()`

UnsetLicense ensures that no value is present for License, not even an explicit nil
### GetEnd

`func (o *SupportContractAssignmentRequest) GetEnd() string`

GetEnd returns the End field if non-nil, zero value otherwise.

### GetEndOk

`func (o *SupportContractAssignmentRequest) GetEndOk() (*string, bool)`

GetEndOk returns a tuple with the End field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnd

`func (o *SupportContractAssignmentRequest) SetEnd(v string)`

SetEnd sets End field to given value.

### HasEnd

`func (o *SupportContractAssignmentRequest) HasEnd() bool`

HasEnd returns a boolean if a field has been set.

### SetEndNil

`func (o *SupportContractAssignmentRequest) SetEndNil(b bool)`

 SetEndNil sets the value for End to be an explicit nil

### UnsetEnd
`func (o *SupportContractAssignmentRequest) UnsetEnd()`

UnsetEnd ensures that no value is present for End, not even an explicit nil
### GetDescription

`func (o *SupportContractAssignmentRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *SupportContractAssignmentRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *SupportContractAssignmentRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *SupportContractAssignmentRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *SupportContractAssignmentRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *SupportContractAssignmentRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *SupportContractAssignmentRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *SupportContractAssignmentRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *SupportContractAssignmentRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *SupportContractAssignmentRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *SupportContractAssignmentRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *SupportContractAssignmentRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *SupportContractAssignmentRequest) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *SupportContractAssignmentRequest) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *SupportContractAssignmentRequest) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *SupportContractAssignmentRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


