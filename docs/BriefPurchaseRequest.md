# BriefPurchaseRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Supplier** | [**BriefPurchaseRequestSupplier**](BriefPurchaseRequestSupplier.md) |  | 
**Name** | **string** |  | 
**Status** | [**BriefPurchaseStatus**](BriefPurchaseStatus.md) |  | 
**Date** | Pointer to **NullableString** | Date when this purchase was made | [optional] 
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewBriefPurchaseRequest

`func NewBriefPurchaseRequest(supplier BriefPurchaseRequestSupplier, name string, status BriefPurchaseStatus, ) *BriefPurchaseRequest`

NewBriefPurchaseRequest instantiates a new BriefPurchaseRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefPurchaseRequestWithDefaults

`func NewBriefPurchaseRequestWithDefaults() *BriefPurchaseRequest`

NewBriefPurchaseRequestWithDefaults instantiates a new BriefPurchaseRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSupplier

`func (o *BriefPurchaseRequest) GetSupplier() BriefPurchaseRequestSupplier`

GetSupplier returns the Supplier field if non-nil, zero value otherwise.

### GetSupplierOk

`func (o *BriefPurchaseRequest) GetSupplierOk() (*BriefPurchaseRequestSupplier, bool)`

GetSupplierOk returns a tuple with the Supplier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSupplier

`func (o *BriefPurchaseRequest) SetSupplier(v BriefPurchaseRequestSupplier)`

SetSupplier sets Supplier field to given value.


### GetName

`func (o *BriefPurchaseRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BriefPurchaseRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BriefPurchaseRequest) SetName(v string)`

SetName sets Name field to given value.


### GetStatus

`func (o *BriefPurchaseRequest) GetStatus() BriefPurchaseStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *BriefPurchaseRequest) GetStatusOk() (*BriefPurchaseStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *BriefPurchaseRequest) SetStatus(v BriefPurchaseStatus)`

SetStatus sets Status field to given value.


### GetDate

`func (o *BriefPurchaseRequest) GetDate() string`

GetDate returns the Date field if non-nil, zero value otherwise.

### GetDateOk

`func (o *BriefPurchaseRequest) GetDateOk() (*string, bool)`

GetDateOk returns a tuple with the Date field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDate

`func (o *BriefPurchaseRequest) SetDate(v string)`

SetDate sets Date field to given value.

### HasDate

`func (o *BriefPurchaseRequest) HasDate() bool`

HasDate returns a boolean if a field has been set.

### SetDateNil

`func (o *BriefPurchaseRequest) SetDateNil(b bool)`

 SetDateNil sets the value for Date to be an explicit nil

### UnsetDate
`func (o *BriefPurchaseRequest) UnsetDate()`

UnsetDate ensures that no value is present for Date, not even an explicit nil
### GetDescription

`func (o *BriefPurchaseRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BriefPurchaseRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BriefPurchaseRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BriefPurchaseRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


