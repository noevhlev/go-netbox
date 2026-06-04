# PluginsLifecycleSupportcontractCreateRequest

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
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]map[string]interface{}** |  | [optional] 

## Methods

### NewPluginsLifecycleSupportcontractCreateRequest

`func NewPluginsLifecycleSupportcontractCreateRequest(vendor BriefLicenseAssignmentRequestVendor, contractId string, ) *PluginsLifecycleSupportcontractCreateRequest`

NewPluginsLifecycleSupportcontractCreateRequest instantiates a new PluginsLifecycleSupportcontractCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsLifecycleSupportcontractCreateRequestWithDefaults

`func NewPluginsLifecycleSupportcontractCreateRequestWithDefaults() *PluginsLifecycleSupportcontractCreateRequest`

NewPluginsLifecycleSupportcontractCreateRequestWithDefaults instantiates a new PluginsLifecycleSupportcontractCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetVendor

`func (o *PluginsLifecycleSupportcontractCreateRequest) GetVendor() BriefLicenseAssignmentRequestVendor`

GetVendor returns the Vendor field if non-nil, zero value otherwise.

### GetVendorOk

`func (o *PluginsLifecycleSupportcontractCreateRequest) GetVendorOk() (*BriefLicenseAssignmentRequestVendor, bool)`

GetVendorOk returns a tuple with the Vendor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendor

`func (o *PluginsLifecycleSupportcontractCreateRequest) SetVendor(v BriefLicenseAssignmentRequestVendor)`

SetVendor sets Vendor field to given value.


### GetContractId

`func (o *PluginsLifecycleSupportcontractCreateRequest) GetContractId() string`

GetContractId returns the ContractId field if non-nil, zero value otherwise.

### GetContractIdOk

`func (o *PluginsLifecycleSupportcontractCreateRequest) GetContractIdOk() (*string, bool)`

GetContractIdOk returns a tuple with the ContractId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContractId

`func (o *PluginsLifecycleSupportcontractCreateRequest) SetContractId(v string)`

SetContractId sets ContractId field to given value.


### GetStart

`func (o *PluginsLifecycleSupportcontractCreateRequest) GetStart() string`

GetStart returns the Start field if non-nil, zero value otherwise.

### GetStartOk

`func (o *PluginsLifecycleSupportcontractCreateRequest) GetStartOk() (*string, bool)`

GetStartOk returns a tuple with the Start field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStart

`func (o *PluginsLifecycleSupportcontractCreateRequest) SetStart(v string)`

SetStart sets Start field to given value.

### HasStart

`func (o *PluginsLifecycleSupportcontractCreateRequest) HasStart() bool`

HasStart returns a boolean if a field has been set.

### GetRenewal

`func (o *PluginsLifecycleSupportcontractCreateRequest) GetRenewal() string`

GetRenewal returns the Renewal field if non-nil, zero value otherwise.

### GetRenewalOk

`func (o *PluginsLifecycleSupportcontractCreateRequest) GetRenewalOk() (*string, bool)`

GetRenewalOk returns a tuple with the Renewal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRenewal

`func (o *PluginsLifecycleSupportcontractCreateRequest) SetRenewal(v string)`

SetRenewal sets Renewal field to given value.

### HasRenewal

`func (o *PluginsLifecycleSupportcontractCreateRequest) HasRenewal() bool`

HasRenewal returns a boolean if a field has been set.

### GetEnd

`func (o *PluginsLifecycleSupportcontractCreateRequest) GetEnd() string`

GetEnd returns the End field if non-nil, zero value otherwise.

### GetEndOk

`func (o *PluginsLifecycleSupportcontractCreateRequest) GetEndOk() (*string, bool)`

GetEndOk returns a tuple with the End field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnd

`func (o *PluginsLifecycleSupportcontractCreateRequest) SetEnd(v string)`

SetEnd sets End field to given value.

### HasEnd

`func (o *PluginsLifecycleSupportcontractCreateRequest) HasEnd() bool`

HasEnd returns a boolean if a field has been set.

### GetDescription

`func (o *PluginsLifecycleSupportcontractCreateRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PluginsLifecycleSupportcontractCreateRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PluginsLifecycleSupportcontractCreateRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PluginsLifecycleSupportcontractCreateRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *PluginsLifecycleSupportcontractCreateRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PluginsLifecycleSupportcontractCreateRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PluginsLifecycleSupportcontractCreateRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PluginsLifecycleSupportcontractCreateRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *PluginsLifecycleSupportcontractCreateRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PluginsLifecycleSupportcontractCreateRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PluginsLifecycleSupportcontractCreateRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PluginsLifecycleSupportcontractCreateRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *PluginsLifecycleSupportcontractCreateRequest) GetCustomFields() map[string]map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *PluginsLifecycleSupportcontractCreateRequest) GetCustomFieldsOk() (*map[string]map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *PluginsLifecycleSupportcontractCreateRequest) SetCustomFields(v map[string]map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *PluginsLifecycleSupportcontractCreateRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


