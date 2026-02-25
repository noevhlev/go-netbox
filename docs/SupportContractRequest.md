# SupportContractRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Vendor** | [**BriefLicenseAssignmentRequestVendor**](BriefLicenseAssignmentRequestVendor.md) |  | 
**ContractId** | **string** |  | 
**Start** | Pointer to **string** |  | [optional] 
**Renewal** | Pointer to **string** |  | [optional] 
**End** | Pointer to **string** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 

## Methods

### NewSupportContractRequest

`func NewSupportContractRequest(vendor BriefLicenseAssignmentRequestVendor, contractId string, ) *SupportContractRequest`

NewSupportContractRequest instantiates a new SupportContractRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSupportContractRequestWithDefaults

`func NewSupportContractRequestWithDefaults() *SupportContractRequest`

NewSupportContractRequestWithDefaults instantiates a new SupportContractRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetVendor

`func (o *SupportContractRequest) GetVendor() BriefLicenseAssignmentRequestVendor`

GetVendor returns the Vendor field if non-nil, zero value otherwise.

### GetVendorOk

`func (o *SupportContractRequest) GetVendorOk() (*BriefLicenseAssignmentRequestVendor, bool)`

GetVendorOk returns a tuple with the Vendor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendor

`func (o *SupportContractRequest) SetVendor(v BriefLicenseAssignmentRequestVendor)`

SetVendor sets Vendor field to given value.


### GetContractId

`func (o *SupportContractRequest) GetContractId() string`

GetContractId returns the ContractId field if non-nil, zero value otherwise.

### GetContractIdOk

`func (o *SupportContractRequest) GetContractIdOk() (*string, bool)`

GetContractIdOk returns a tuple with the ContractId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContractId

`func (o *SupportContractRequest) SetContractId(v string)`

SetContractId sets ContractId field to given value.


### GetStart

`func (o *SupportContractRequest) GetStart() string`

GetStart returns the Start field if non-nil, zero value otherwise.

### GetStartOk

`func (o *SupportContractRequest) GetStartOk() (*string, bool)`

GetStartOk returns a tuple with the Start field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStart

`func (o *SupportContractRequest) SetStart(v string)`

SetStart sets Start field to given value.

### HasStart

`func (o *SupportContractRequest) HasStart() bool`

HasStart returns a boolean if a field has been set.

### GetRenewal

`func (o *SupportContractRequest) GetRenewal() string`

GetRenewal returns the Renewal field if non-nil, zero value otherwise.

### GetRenewalOk

`func (o *SupportContractRequest) GetRenewalOk() (*string, bool)`

GetRenewalOk returns a tuple with the Renewal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRenewal

`func (o *SupportContractRequest) SetRenewal(v string)`

SetRenewal sets Renewal field to given value.

### HasRenewal

`func (o *SupportContractRequest) HasRenewal() bool`

HasRenewal returns a boolean if a field has been set.

### GetEnd

`func (o *SupportContractRequest) GetEnd() string`

GetEnd returns the End field if non-nil, zero value otherwise.

### GetEndOk

`func (o *SupportContractRequest) GetEndOk() (*string, bool)`

GetEndOk returns a tuple with the End field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnd

`func (o *SupportContractRequest) SetEnd(v string)`

SetEnd sets End field to given value.

### HasEnd

`func (o *SupportContractRequest) HasEnd() bool`

HasEnd returns a boolean if a field has been set.

### GetDescription

`func (o *SupportContractRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *SupportContractRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *SupportContractRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *SupportContractRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *SupportContractRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *SupportContractRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *SupportContractRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *SupportContractRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


