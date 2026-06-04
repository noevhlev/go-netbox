# PatchedDeliveryRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Purchase** | Pointer to [**DeliveryRequestPurchase**](DeliveryRequestPurchase.md) |  | [optional] 
**Name** | Pointer to **string** |  | [optional] 
**Date** | Pointer to **NullableString** | Date when this delivery was made | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Owner** | Pointer to [**NullableASNRangeRequestOwner**](ASNRangeRequestOwner.md) |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**ReceivingContact** | Pointer to [**NullableAssetRequestContact**](AssetRequestContact.md) |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 

## Methods

### NewPatchedDeliveryRequest

`func NewPatchedDeliveryRequest() *PatchedDeliveryRequest`

NewPatchedDeliveryRequest instantiates a new PatchedDeliveryRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedDeliveryRequestWithDefaults

`func NewPatchedDeliveryRequestWithDefaults() *PatchedDeliveryRequest`

NewPatchedDeliveryRequestWithDefaults instantiates a new PatchedDeliveryRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPurchase

`func (o *PatchedDeliveryRequest) GetPurchase() DeliveryRequestPurchase`

GetPurchase returns the Purchase field if non-nil, zero value otherwise.

### GetPurchaseOk

`func (o *PatchedDeliveryRequest) GetPurchaseOk() (*DeliveryRequestPurchase, bool)`

GetPurchaseOk returns a tuple with the Purchase field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPurchase

`func (o *PatchedDeliveryRequest) SetPurchase(v DeliveryRequestPurchase)`

SetPurchase sets Purchase field to given value.

### HasPurchase

`func (o *PatchedDeliveryRequest) HasPurchase() bool`

HasPurchase returns a boolean if a field has been set.

### GetName

`func (o *PatchedDeliveryRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PatchedDeliveryRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PatchedDeliveryRequest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *PatchedDeliveryRequest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDate

`func (o *PatchedDeliveryRequest) GetDate() string`

GetDate returns the Date field if non-nil, zero value otherwise.

### GetDateOk

`func (o *PatchedDeliveryRequest) GetDateOk() (*string, bool)`

GetDateOk returns a tuple with the Date field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDate

`func (o *PatchedDeliveryRequest) SetDate(v string)`

SetDate sets Date field to given value.

### HasDate

`func (o *PatchedDeliveryRequest) HasDate() bool`

HasDate returns a boolean if a field has been set.

### SetDateNil

`func (o *PatchedDeliveryRequest) SetDateNil(b bool)`

 SetDateNil sets the value for Date to be an explicit nil

### UnsetDate
`func (o *PatchedDeliveryRequest) UnsetDate()`

UnsetDate ensures that no value is present for Date, not even an explicit nil
### GetDescription

`func (o *PatchedDeliveryRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PatchedDeliveryRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PatchedDeliveryRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PatchedDeliveryRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetOwner

`func (o *PatchedDeliveryRequest) GetOwner() ASNRangeRequestOwner`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *PatchedDeliveryRequest) GetOwnerOk() (*ASNRangeRequestOwner, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *PatchedDeliveryRequest) SetOwner(v ASNRangeRequestOwner)`

SetOwner sets Owner field to given value.

### HasOwner

`func (o *PatchedDeliveryRequest) HasOwner() bool`

HasOwner returns a boolean if a field has been set.

### SetOwnerNil

`func (o *PatchedDeliveryRequest) SetOwnerNil(b bool)`

 SetOwnerNil sets the value for Owner to be an explicit nil

### UnsetOwner
`func (o *PatchedDeliveryRequest) UnsetOwner()`

UnsetOwner ensures that no value is present for Owner, not even an explicit nil
### GetComments

`func (o *PatchedDeliveryRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PatchedDeliveryRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PatchedDeliveryRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PatchedDeliveryRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetReceivingContact

`func (o *PatchedDeliveryRequest) GetReceivingContact() AssetRequestContact`

GetReceivingContact returns the ReceivingContact field if non-nil, zero value otherwise.

### GetReceivingContactOk

`func (o *PatchedDeliveryRequest) GetReceivingContactOk() (*AssetRequestContact, bool)`

GetReceivingContactOk returns a tuple with the ReceivingContact field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReceivingContact

`func (o *PatchedDeliveryRequest) SetReceivingContact(v AssetRequestContact)`

SetReceivingContact sets ReceivingContact field to given value.

### HasReceivingContact

`func (o *PatchedDeliveryRequest) HasReceivingContact() bool`

HasReceivingContact returns a boolean if a field has been set.

### SetReceivingContactNil

`func (o *PatchedDeliveryRequest) SetReceivingContactNil(b bool)`

 SetReceivingContactNil sets the value for ReceivingContact to be an explicit nil

### UnsetReceivingContact
`func (o *PatchedDeliveryRequest) UnsetReceivingContact()`

UnsetReceivingContact ensures that no value is present for ReceivingContact, not even an explicit nil
### GetTags

`func (o *PatchedDeliveryRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PatchedDeliveryRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PatchedDeliveryRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PatchedDeliveryRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *PatchedDeliveryRequest) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *PatchedDeliveryRequest) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *PatchedDeliveryRequest) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *PatchedDeliveryRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


