# BriefSupportContractRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Vendor** | [**BriefLicenseAssignmentRequestVendor**](BriefLicenseAssignmentRequestVendor.md) |  | 
**ContractId** | **string** |  | 

## Methods

### NewBriefSupportContractRequest

`func NewBriefSupportContractRequest(vendor BriefLicenseAssignmentRequestVendor, contractId string, ) *BriefSupportContractRequest`

NewBriefSupportContractRequest instantiates a new BriefSupportContractRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefSupportContractRequestWithDefaults

`func NewBriefSupportContractRequestWithDefaults() *BriefSupportContractRequest`

NewBriefSupportContractRequestWithDefaults instantiates a new BriefSupportContractRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetVendor

`func (o *BriefSupportContractRequest) GetVendor() BriefLicenseAssignmentRequestVendor`

GetVendor returns the Vendor field if non-nil, zero value otherwise.

### GetVendorOk

`func (o *BriefSupportContractRequest) GetVendorOk() (*BriefLicenseAssignmentRequestVendor, bool)`

GetVendorOk returns a tuple with the Vendor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendor

`func (o *BriefSupportContractRequest) SetVendor(v BriefLicenseAssignmentRequestVendor)`

SetVendor sets Vendor field to given value.


### GetContractId

`func (o *BriefSupportContractRequest) GetContractId() string`

GetContractId returns the ContractId field if non-nil, zero value otherwise.

### GetContractIdOk

`func (o *BriefSupportContractRequest) GetContractIdOk() (*string, bool)`

GetContractIdOk returns a tuple with the ContractId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContractId

`func (o *BriefSupportContractRequest) SetContractId(v string)`

SetContractId sets ContractId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


