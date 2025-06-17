# DeliveryRequestPurchase

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Supplier** | [**BriefPurchaseRequestSupplier**](BriefPurchaseRequestSupplier.md) |  | 
**Name** | **string** |  | 
**Status** | [**BriefPurchaseStatus**](BriefPurchaseStatus.md) |  | 
**Date** | Pointer to **NullableString** | Date when this purchase was made | [optional] 
**Description** | Pointer to **string** |  | [optional] 

## Methods

### NewDeliveryRequestPurchase

`func NewDeliveryRequestPurchase(supplier BriefPurchaseRequestSupplier, name string, status BriefPurchaseStatus, ) *DeliveryRequestPurchase`

NewDeliveryRequestPurchase instantiates a new DeliveryRequestPurchase object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewDeliveryRequestPurchaseWithDefaults

`func NewDeliveryRequestPurchaseWithDefaults() *DeliveryRequestPurchase`

NewDeliveryRequestPurchaseWithDefaults instantiates a new DeliveryRequestPurchase object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSupplier

`func (o *DeliveryRequestPurchase) GetSupplier() BriefPurchaseRequestSupplier`

GetSupplier returns the Supplier field if non-nil, zero value otherwise.

### GetSupplierOk

`func (o *DeliveryRequestPurchase) GetSupplierOk() (*BriefPurchaseRequestSupplier, bool)`

GetSupplierOk returns a tuple with the Supplier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSupplier

`func (o *DeliveryRequestPurchase) SetSupplier(v BriefPurchaseRequestSupplier)`

SetSupplier sets Supplier field to given value.


### GetName

`func (o *DeliveryRequestPurchase) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *DeliveryRequestPurchase) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *DeliveryRequestPurchase) SetName(v string)`

SetName sets Name field to given value.


### GetStatus

`func (o *DeliveryRequestPurchase) GetStatus() BriefPurchaseStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *DeliveryRequestPurchase) GetStatusOk() (*BriefPurchaseStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *DeliveryRequestPurchase) SetStatus(v BriefPurchaseStatus)`

SetStatus sets Status field to given value.


### GetDate

`func (o *DeliveryRequestPurchase) GetDate() string`

GetDate returns the Date field if non-nil, zero value otherwise.

### GetDateOk

`func (o *DeliveryRequestPurchase) GetDateOk() (*string, bool)`

GetDateOk returns a tuple with the Date field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDate

`func (o *DeliveryRequestPurchase) SetDate(v string)`

SetDate sets Date field to given value.

### HasDate

`func (o *DeliveryRequestPurchase) HasDate() bool`

HasDate returns a boolean if a field has been set.

### SetDateNil

`func (o *DeliveryRequestPurchase) SetDateNil(b bool)`

 SetDateNil sets the value for Date to be an explicit nil

### UnsetDate
`func (o *DeliveryRequestPurchase) UnsetDate()`

UnsetDate ensures that no value is present for Date, not even an explicit nil
### GetDescription

`func (o *DeliveryRequestPurchase) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *DeliveryRequestPurchase) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *DeliveryRequestPurchase) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *DeliveryRequestPurchase) HasDescription() bool`

HasDescription returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


