# BriefSupportContract

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | **string** |  | [readonly] 
**Id** | **int32** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Vendor** | [**BriefVendor**](BriefVendor.md) |  | 
**ContractId** | **string** |  | 

## Methods

### NewBriefSupportContract

`func NewBriefSupportContract(url string, id int32, display string, vendor BriefVendor, contractId string, ) *BriefSupportContract`

NewBriefSupportContract instantiates a new BriefSupportContract object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefSupportContractWithDefaults

`func NewBriefSupportContractWithDefaults() *BriefSupportContract`

NewBriefSupportContractWithDefaults instantiates a new BriefSupportContract object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUrl

`func (o *BriefSupportContract) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *BriefSupportContract) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *BriefSupportContract) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetId

`func (o *BriefSupportContract) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BriefSupportContract) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BriefSupportContract) SetId(v int32)`

SetId sets Id field to given value.


### GetDisplay

`func (o *BriefSupportContract) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *BriefSupportContract) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *BriefSupportContract) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetVendor

`func (o *BriefSupportContract) GetVendor() BriefVendor`

GetVendor returns the Vendor field if non-nil, zero value otherwise.

### GetVendorOk

`func (o *BriefSupportContract) GetVendorOk() (*BriefVendor, bool)`

GetVendorOk returns a tuple with the Vendor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVendor

`func (o *BriefSupportContract) SetVendor(v BriefVendor)`

SetVendor sets Vendor field to given value.


### GetContractId

`func (o *BriefSupportContract) GetContractId() string`

GetContractId returns the ContractId field if non-nil, zero value otherwise.

### GetContractIdOk

`func (o *BriefSupportContract) GetContractIdOk() (*string, bool)`

GetContractIdOk returns a tuple with the ContractId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContractId

`func (o *BriefSupportContract) SetContractId(v string)`

SetContractId sets ContractId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


