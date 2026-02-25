# PluginsLifecycleSupportcontractassignmentCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Contract** | [**PatchedSupportContractAssignmentRequestContract**](PatchedSupportContractAssignmentRequestContract.md) |  | 
**Sku** | Pointer to [**NullablePatchedSupportContractAssignmentRequestSku**](PatchedSupportContractAssignmentRequestSku.md) |  | [optional] 
**Device** | Pointer to [**NullableAssetRequestDevice**](AssetRequestDevice.md) |  | [optional] 
**License** | Pointer to [**NullablePatchedSupportContractAssignmentRequestLicense**](PatchedSupportContractAssignmentRequestLicense.md) |  | [optional] 
**End** | Pointer to **NullableString** | A unique end date varying from the contract | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 

## Methods

### NewPluginsLifecycleSupportcontractassignmentCreateRequest

`func NewPluginsLifecycleSupportcontractassignmentCreateRequest(contract PatchedSupportContractAssignmentRequestContract, ) *PluginsLifecycleSupportcontractassignmentCreateRequest`

NewPluginsLifecycleSupportcontractassignmentCreateRequest instantiates a new PluginsLifecycleSupportcontractassignmentCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsLifecycleSupportcontractassignmentCreateRequestWithDefaults

`func NewPluginsLifecycleSupportcontractassignmentCreateRequestWithDefaults() *PluginsLifecycleSupportcontractassignmentCreateRequest`

NewPluginsLifecycleSupportcontractassignmentCreateRequestWithDefaults instantiates a new PluginsLifecycleSupportcontractassignmentCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetContract

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) GetContract() PatchedSupportContractAssignmentRequestContract`

GetContract returns the Contract field if non-nil, zero value otherwise.

### GetContractOk

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) GetContractOk() (*PatchedSupportContractAssignmentRequestContract, bool)`

GetContractOk returns a tuple with the Contract field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContract

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) SetContract(v PatchedSupportContractAssignmentRequestContract)`

SetContract sets Contract field to given value.


### GetSku

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) GetSku() PatchedSupportContractAssignmentRequestSku`

GetSku returns the Sku field if non-nil, zero value otherwise.

### GetSkuOk

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) GetSkuOk() (*PatchedSupportContractAssignmentRequestSku, bool)`

GetSkuOk returns a tuple with the Sku field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSku

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) SetSku(v PatchedSupportContractAssignmentRequestSku)`

SetSku sets Sku field to given value.

### HasSku

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) HasSku() bool`

HasSku returns a boolean if a field has been set.

### SetSkuNil

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) SetSkuNil(b bool)`

 SetSkuNil sets the value for Sku to be an explicit nil

### UnsetSku
`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) UnsetSku()`

UnsetSku ensures that no value is present for Sku, not even an explicit nil
### GetDevice

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) GetDevice() AssetRequestDevice`

GetDevice returns the Device field if non-nil, zero value otherwise.

### GetDeviceOk

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) GetDeviceOk() (*AssetRequestDevice, bool)`

GetDeviceOk returns a tuple with the Device field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDevice

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) SetDevice(v AssetRequestDevice)`

SetDevice sets Device field to given value.

### HasDevice

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) HasDevice() bool`

HasDevice returns a boolean if a field has been set.

### SetDeviceNil

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) SetDeviceNil(b bool)`

 SetDeviceNil sets the value for Device to be an explicit nil

### UnsetDevice
`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) UnsetDevice()`

UnsetDevice ensures that no value is present for Device, not even an explicit nil
### GetLicense

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) GetLicense() PatchedSupportContractAssignmentRequestLicense`

GetLicense returns the License field if non-nil, zero value otherwise.

### GetLicenseOk

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) GetLicenseOk() (*PatchedSupportContractAssignmentRequestLicense, bool)`

GetLicenseOk returns a tuple with the License field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLicense

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) SetLicense(v PatchedSupportContractAssignmentRequestLicense)`

SetLicense sets License field to given value.

### HasLicense

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) HasLicense() bool`

HasLicense returns a boolean if a field has been set.

### SetLicenseNil

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) SetLicenseNil(b bool)`

 SetLicenseNil sets the value for License to be an explicit nil

### UnsetLicense
`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) UnsetLicense()`

UnsetLicense ensures that no value is present for License, not even an explicit nil
### GetEnd

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) GetEnd() string`

GetEnd returns the End field if non-nil, zero value otherwise.

### GetEndOk

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) GetEndOk() (*string, bool)`

GetEndOk returns a tuple with the End field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnd

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) SetEnd(v string)`

SetEnd sets End field to given value.

### HasEnd

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) HasEnd() bool`

HasEnd returns a boolean if a field has been set.

### SetEndNil

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) SetEndNil(b bool)`

 SetEndNil sets the value for End to be an explicit nil

### UnsetEnd
`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) UnsetEnd()`

UnsetEnd ensures that no value is present for End, not even an explicit nil
### GetDescription

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PluginsLifecycleSupportcontractassignmentCreateRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


