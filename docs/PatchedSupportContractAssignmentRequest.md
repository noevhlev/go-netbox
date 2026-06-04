# PatchedSupportContractAssignmentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Contract** | Pointer to [**PatchedSupportContractAssignmentRequestContract**](PatchedSupportContractAssignmentRequestContract.md) |  | [optional] 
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

### NewPatchedSupportContractAssignmentRequest

`func NewPatchedSupportContractAssignmentRequest() *PatchedSupportContractAssignmentRequest`

NewPatchedSupportContractAssignmentRequest instantiates a new PatchedSupportContractAssignmentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedSupportContractAssignmentRequestWithDefaults

`func NewPatchedSupportContractAssignmentRequestWithDefaults() *PatchedSupportContractAssignmentRequest`

NewPatchedSupportContractAssignmentRequestWithDefaults instantiates a new PatchedSupportContractAssignmentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContract

`func (o *PatchedSupportContractAssignmentRequest) GetContract() PatchedSupportContractAssignmentRequestContract`

GetContract returns the Contract field if non-nil, zero value otherwise.

### GetContractOk

`func (o *PatchedSupportContractAssignmentRequest) GetContractOk() (*PatchedSupportContractAssignmentRequestContract, bool)`

GetContractOk returns a tuple with the Contract field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContract

`func (o *PatchedSupportContractAssignmentRequest) SetContract(v PatchedSupportContractAssignmentRequestContract)`

SetContract sets Contract field to given value.

### HasContract

`func (o *PatchedSupportContractAssignmentRequest) HasContract() bool`

HasContract returns a boolean if a field has been set.

### GetSku

`func (o *PatchedSupportContractAssignmentRequest) GetSku() PatchedSupportContractAssignmentRequestSku`

GetSku returns the Sku field if non-nil, zero value otherwise.

### GetSkuOk

`func (o *PatchedSupportContractAssignmentRequest) GetSkuOk() (*PatchedSupportContractAssignmentRequestSku, bool)`

GetSkuOk returns a tuple with the Sku field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSku

`func (o *PatchedSupportContractAssignmentRequest) SetSku(v PatchedSupportContractAssignmentRequestSku)`

SetSku sets Sku field to given value.

### HasSku

`func (o *PatchedSupportContractAssignmentRequest) HasSku() bool`

HasSku returns a boolean if a field has been set.

### SetSkuNil

`func (o *PatchedSupportContractAssignmentRequest) SetSkuNil(b bool)`

 SetSkuNil sets the value for Sku to be an explicit nil

### UnsetSku
`func (o *PatchedSupportContractAssignmentRequest) UnsetSku()`

UnsetSku ensures that no value is present for Sku, not even an explicit nil
### GetDevice

`func (o *PatchedSupportContractAssignmentRequest) GetDevice() AssetRequestDevice`

GetDevice returns the Device field if non-nil, zero value otherwise.

### GetDeviceOk

`func (o *PatchedSupportContractAssignmentRequest) GetDeviceOk() (*AssetRequestDevice, bool)`

GetDeviceOk returns a tuple with the Device field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDevice

`func (o *PatchedSupportContractAssignmentRequest) SetDevice(v AssetRequestDevice)`

SetDevice sets Device field to given value.

### HasDevice

`func (o *PatchedSupportContractAssignmentRequest) HasDevice() bool`

HasDevice returns a boolean if a field has been set.

### SetDeviceNil

`func (o *PatchedSupportContractAssignmentRequest) SetDeviceNil(b bool)`

 SetDeviceNil sets the value for Device to be an explicit nil

### UnsetDevice
`func (o *PatchedSupportContractAssignmentRequest) UnsetDevice()`

UnsetDevice ensures that no value is present for Device, not even an explicit nil
### GetModule

`func (o *PatchedSupportContractAssignmentRequest) GetModule() AssetRequestModule`

GetModule returns the Module field if non-nil, zero value otherwise.

### GetModuleOk

`func (o *PatchedSupportContractAssignmentRequest) GetModuleOk() (*AssetRequestModule, bool)`

GetModuleOk returns a tuple with the Module field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModule

`func (o *PatchedSupportContractAssignmentRequest) SetModule(v AssetRequestModule)`

SetModule sets Module field to given value.

### HasModule

`func (o *PatchedSupportContractAssignmentRequest) HasModule() bool`

HasModule returns a boolean if a field has been set.

### SetModuleNil

`func (o *PatchedSupportContractAssignmentRequest) SetModuleNil(b bool)`

 SetModuleNil sets the value for Module to be an explicit nil

### UnsetModule
`func (o *PatchedSupportContractAssignmentRequest) UnsetModule()`

UnsetModule ensures that no value is present for Module, not even an explicit nil
### GetVirtualMachine

`func (o *PatchedSupportContractAssignmentRequest) GetVirtualMachine() BGPSessionRequestVirtualmachine`

GetVirtualMachine returns the VirtualMachine field if non-nil, zero value otherwise.

### GetVirtualMachineOk

`func (o *PatchedSupportContractAssignmentRequest) GetVirtualMachineOk() (*BGPSessionRequestVirtualmachine, bool)`

GetVirtualMachineOk returns a tuple with the VirtualMachine field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVirtualMachine

`func (o *PatchedSupportContractAssignmentRequest) SetVirtualMachine(v BGPSessionRequestVirtualmachine)`

SetVirtualMachine sets VirtualMachine field to given value.

### HasVirtualMachine

`func (o *PatchedSupportContractAssignmentRequest) HasVirtualMachine() bool`

HasVirtualMachine returns a boolean if a field has been set.

### SetVirtualMachineNil

`func (o *PatchedSupportContractAssignmentRequest) SetVirtualMachineNil(b bool)`

 SetVirtualMachineNil sets the value for VirtualMachine to be an explicit nil

### UnsetVirtualMachine
`func (o *PatchedSupportContractAssignmentRequest) UnsetVirtualMachine()`

UnsetVirtualMachine ensures that no value is present for VirtualMachine, not even an explicit nil
### GetLicense

`func (o *PatchedSupportContractAssignmentRequest) GetLicense() PatchedSupportContractAssignmentRequestLicense`

GetLicense returns the License field if non-nil, zero value otherwise.

### GetLicenseOk

`func (o *PatchedSupportContractAssignmentRequest) GetLicenseOk() (*PatchedSupportContractAssignmentRequestLicense, bool)`

GetLicenseOk returns a tuple with the License field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicense

`func (o *PatchedSupportContractAssignmentRequest) SetLicense(v PatchedSupportContractAssignmentRequestLicense)`

SetLicense sets License field to given value.

### HasLicense

`func (o *PatchedSupportContractAssignmentRequest) HasLicense() bool`

HasLicense returns a boolean if a field has been set.

### SetLicenseNil

`func (o *PatchedSupportContractAssignmentRequest) SetLicenseNil(b bool)`

 SetLicenseNil sets the value for License to be an explicit nil

### UnsetLicense
`func (o *PatchedSupportContractAssignmentRequest) UnsetLicense()`

UnsetLicense ensures that no value is present for License, not even an explicit nil
### GetEnd

`func (o *PatchedSupportContractAssignmentRequest) GetEnd() string`

GetEnd returns the End field if non-nil, zero value otherwise.

### GetEndOk

`func (o *PatchedSupportContractAssignmentRequest) GetEndOk() (*string, bool)`

GetEndOk returns a tuple with the End field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnd

`func (o *PatchedSupportContractAssignmentRequest) SetEnd(v string)`

SetEnd sets End field to given value.

### HasEnd

`func (o *PatchedSupportContractAssignmentRequest) HasEnd() bool`

HasEnd returns a boolean if a field has been set.

### SetEndNil

`func (o *PatchedSupportContractAssignmentRequest) SetEndNil(b bool)`

 SetEndNil sets the value for End to be an explicit nil

### UnsetEnd
`func (o *PatchedSupportContractAssignmentRequest) UnsetEnd()`

UnsetEnd ensures that no value is present for End, not even an explicit nil
### GetDescription

`func (o *PatchedSupportContractAssignmentRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PatchedSupportContractAssignmentRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PatchedSupportContractAssignmentRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PatchedSupportContractAssignmentRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *PatchedSupportContractAssignmentRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PatchedSupportContractAssignmentRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PatchedSupportContractAssignmentRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PatchedSupportContractAssignmentRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *PatchedSupportContractAssignmentRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PatchedSupportContractAssignmentRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PatchedSupportContractAssignmentRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PatchedSupportContractAssignmentRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *PatchedSupportContractAssignmentRequest) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *PatchedSupportContractAssignmentRequest) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *PatchedSupportContractAssignmentRequest) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *PatchedSupportContractAssignmentRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


