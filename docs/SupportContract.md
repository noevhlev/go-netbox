# SupportContract

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | **string** |  | [readonly] 
**Id** | **int32** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Vendor** | [**BriefVendor**](BriefVendor.md) |  | 
**ContractId** | **string** |  | 
**Start** | Pointer to **string** |  | [optional] 
**Renewal** | Pointer to **string** |  | [optional] 
**End** | Pointer to **string** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTag**](NestedTag.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 

## Methods

### NewSupportContract

`func NewSupportContract(url string, id int32, display string, vendor BriefVendor, contractId string, ) *SupportContract`

NewSupportContract instantiates a new SupportContract object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSupportContractWithDefaults

`func NewSupportContractWithDefaults() *SupportContract`

NewSupportContractWithDefaults instantiates a new SupportContract object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUrl

`func (o *SupportContract) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *SupportContract) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *SupportContract) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetId

`func (o *SupportContract) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *SupportContract) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *SupportContract) SetId(v int32)`

SetId sets Id field to given value.


### GetDisplay

`func (o *SupportContract) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *SupportContract) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *SupportContract) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetVendor

`func (o *SupportContract) GetVendor() BriefVendor`

GetVendor returns the Vendor field if non-nil, zero value otherwise.

### GetVendorOk

`func (o *SupportContract) GetVendorOk() (*BriefVendor, bool)`

GetVendorOk returns a tuple with the Vendor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendor

`func (o *SupportContract) SetVendor(v BriefVendor)`

SetVendor sets Vendor field to given value.


### GetContractId

`func (o *SupportContract) GetContractId() string`

GetContractId returns the ContractId field if non-nil, zero value otherwise.

### GetContractIdOk

`func (o *SupportContract) GetContractIdOk() (*string, bool)`

GetContractIdOk returns a tuple with the ContractId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContractId

`func (o *SupportContract) SetContractId(v string)`

SetContractId sets ContractId field to given value.


### GetStart

`func (o *SupportContract) GetStart() string`

GetStart returns the Start field if non-nil, zero value otherwise.

### GetStartOk

`func (o *SupportContract) GetStartOk() (*string, bool)`

GetStartOk returns a tuple with the Start field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStart

`func (o *SupportContract) SetStart(v string)`

SetStart sets Start field to given value.

### HasStart

`func (o *SupportContract) HasStart() bool`

HasStart returns a boolean if a field has been set.

### GetRenewal

`func (o *SupportContract) GetRenewal() string`

GetRenewal returns the Renewal field if non-nil, zero value otherwise.

### GetRenewalOk

`func (o *SupportContract) GetRenewalOk() (*string, bool)`

GetRenewalOk returns a tuple with the Renewal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRenewal

`func (o *SupportContract) SetRenewal(v string)`

SetRenewal sets Renewal field to given value.

### HasRenewal

`func (o *SupportContract) HasRenewal() bool`

HasRenewal returns a boolean if a field has been set.

### GetEnd

`func (o *SupportContract) GetEnd() string`

GetEnd returns the End field if non-nil, zero value otherwise.

### GetEndOk

`func (o *SupportContract) GetEndOk() (*string, bool)`

GetEndOk returns a tuple with the End field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEnd

`func (o *SupportContract) SetEnd(v string)`

SetEnd sets End field to given value.

### HasEnd

`func (o *SupportContract) HasEnd() bool`

HasEnd returns a boolean if a field has been set.

### GetDescription

`func (o *SupportContract) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *SupportContract) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *SupportContract) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *SupportContract) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *SupportContract) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *SupportContract) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *SupportContract) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *SupportContract) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *SupportContract) GetTags() []NestedTag`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *SupportContract) GetTagsOk() (*[]NestedTag, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *SupportContract) SetTags(v []NestedTag)`

SetTags sets Tags field to given value.

### HasTags

`func (o *SupportContract) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *SupportContract) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *SupportContract) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *SupportContract) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *SupportContract) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


