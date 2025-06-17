# BriefPurchase

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **int32** |  | [readonly] 
**Url** | **string** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**Supplier** | [**BriefSupplier**](BriefSupplier.md) |  | 
**Name** | **string** |  | 
**Status** | [**BriefPurchaseStatus**](BriefPurchaseStatus.md) |  | 
**Date** | Pointer to **NullableString** | Date when this purchase was made | [optional] 
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewBriefPurchase

`func NewBriefPurchase(id int32, url string, display string, supplier BriefSupplier, name string, status BriefPurchaseStatus, ) *BriefPurchase`

NewBriefPurchase instantiates a new BriefPurchase object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewBriefPurchaseWithDefaults

`func NewBriefPurchaseWithDefaults() *BriefPurchase`

NewBriefPurchaseWithDefaults instantiates a new BriefPurchase object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetId

`func (o *BriefPurchase) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *BriefPurchase) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *BriefPurchase) SetId(v int32)`

SetId sets Id field to given value.


### GetUrl

`func (o *BriefPurchase) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *BriefPurchase) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *BriefPurchase) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetDisplay

`func (o *BriefPurchase) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *BriefPurchase) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *BriefPurchase) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetSupplier

`func (o *BriefPurchase) GetSupplier() BriefSupplier`

GetSupplier returns the Supplier field if non-nil, zero value otherwise.

### GetSupplierOk

`func (o *BriefPurchase) GetSupplierOk() (*BriefSupplier, bool)`

GetSupplierOk returns a tuple with the Supplier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSupplier

`func (o *BriefPurchase) SetSupplier(v BriefSupplier)`

SetSupplier sets Supplier field to given value.


### GetName

`func (o *BriefPurchase) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *BriefPurchase) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *BriefPurchase) SetName(v string)`

SetName sets Name field to given value.


### GetStatus

`func (o *BriefPurchase) GetStatus() BriefPurchaseStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *BriefPurchase) GetStatusOk() (*BriefPurchaseStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *BriefPurchase) SetStatus(v BriefPurchaseStatus)`

SetStatus sets Status field to given value.


### GetDate

`func (o *BriefPurchase) GetDate() string`

GetDate returns the Date field if non-nil, zero value otherwise.

### GetDateOk

`func (o *BriefPurchase) GetDateOk() (*string, bool)`

GetDateOk returns a tuple with the Date field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDate

`func (o *BriefPurchase) SetDate(v string)`

SetDate sets Date field to given value.

### HasDate

`func (o *BriefPurchase) HasDate() bool`

HasDate returns a boolean if a field has been set.

### SetDateNil

`func (o *BriefPurchase) SetDateNil(b bool)`

 SetDateNil sets the value for Date to be an explicit nil

### UnsetDate
`func (o *BriefPurchase) UnsetDate()`

UnsetDate ensures that no value is present for Date, not even an explicit nil
### GetDescription

`func (o *BriefPurchase) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *BriefPurchase) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *BriefPurchase) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *BriefPurchase) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


