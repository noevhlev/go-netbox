# PatchedAssetRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | Pointer to **string** | Can be used to quickly identify a particular asset | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**AssetTag** | Pointer to **NullableString** | Identifier assigned by owner | [optional] 
**Serial** | Pointer to **NullableString** | Identifier assigned by manufacturer | [optional] 
**Status** | Pointer to [**AssetStatus**](AssetStatus.md) |  | [optional] 
**DeviceType** | Pointer to [**NullableAssetRequestDeviceType**](AssetRequestDeviceType.md) |  | [optional] 
**Device** | Pointer to [**NullableAssetRequestDevice**](AssetRequestDevice.md) |  | [optional] 
**ModuleType** | Pointer to [**NullableAssetRequestModuleType**](AssetRequestModuleType.md) |  | [optional] 
**Module** | Pointer to [**NullableAssetRequestModule**](AssetRequestModule.md) |  | [optional] 
**InventoryitemType** | Pointer to [**NullableAssetRequestInventoryitemType**](AssetRequestInventoryitemType.md) |  | [optional] 
**Inventoryitem** | Pointer to [**NullableAssetRequestInventoryitem**](AssetRequestInventoryitem.md) |  | [optional] 
**RackType** | Pointer to [**NullableAssetRequestRackType**](AssetRequestRackType.md) |  | [optional] 
**Rack** | Pointer to [**NullableAssetRequestRack**](AssetRequestRack.md) |  | [optional] 
**Tenant** | Pointer to [**NullableASNRangeRequestTenant**](ASNRangeRequestTenant.md) |  | [optional] 
**Contact** | Pointer to [**NullableAssetRequestContact**](AssetRequestContact.md) |  | [optional] 
**StorageLocation** | Pointer to [**NullableAssetRequestStorageLocation**](AssetRequestStorageLocation.md) |  | [optional] 
**OwningTenant** | Pointer to [**NullableASNRangeRequestTenant**](ASNRangeRequestTenant.md) |  | [optional] 
**Delivery** | Pointer to [**NullableAssetRequestDelivery**](AssetRequestDelivery.md) |  | [optional] 
**Purchase** | Pointer to [**NullableAssetRequestPurchase**](AssetRequestPurchase.md) |  | [optional] 
**WarrantyStart** | Pointer to **NullableString** | First date warranty for this asset is valid | [optional] 
**WarrantyEnd** | Pointer to **NullableString** | Last date warranty for this asset is valid | [optional] 
**Owner** | Pointer to [**NullableASNRangeRequestOwner**](ASNRangeRequestOwner.md) |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 

## Methods

### NewPatchedAssetRequest

`func NewPatchedAssetRequest() *PatchedAssetRequest`

NewPatchedAssetRequest instantiates a new PatchedAssetRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedAssetRequestWithDefaults

`func NewPatchedAssetRequestWithDefaults() *PatchedAssetRequest`

NewPatchedAssetRequestWithDefaults instantiates a new PatchedAssetRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PatchedAssetRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PatchedAssetRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PatchedAssetRequest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *PatchedAssetRequest) HasName() bool`

HasName returns a boolean if a field has been set.

### GetDescription

`func (o *PatchedAssetRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PatchedAssetRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PatchedAssetRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PatchedAssetRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetAssetTag

`func (o *PatchedAssetRequest) GetAssetTag() string`

GetAssetTag returns the AssetTag field if non-nil, zero value otherwise.

### GetAssetTagOk

`func (o *PatchedAssetRequest) GetAssetTagOk() (*string, bool)`

GetAssetTagOk returns a tuple with the AssetTag field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssetTag

`func (o *PatchedAssetRequest) SetAssetTag(v string)`

SetAssetTag sets AssetTag field to given value.

### HasAssetTag

`func (o *PatchedAssetRequest) HasAssetTag() bool`

HasAssetTag returns a boolean if a field has been set.

### SetAssetTagNil

`func (o *PatchedAssetRequest) SetAssetTagNil(b bool)`

 SetAssetTagNil sets the value for AssetTag to be an explicit nil

### UnsetAssetTag
`func (o *PatchedAssetRequest) UnsetAssetTag()`

UnsetAssetTag ensures that no value is present for AssetTag, not even an explicit nil
### GetSerial

`func (o *PatchedAssetRequest) GetSerial() string`

GetSerial returns the Serial field if non-nil, zero value otherwise.

### GetSerialOk

`func (o *PatchedAssetRequest) GetSerialOk() (*string, bool)`

GetSerialOk returns a tuple with the Serial field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSerial

`func (o *PatchedAssetRequest) SetSerial(v string)`

SetSerial sets Serial field to given value.

### HasSerial

`func (o *PatchedAssetRequest) HasSerial() bool`

HasSerial returns a boolean if a field has been set.

### SetSerialNil

`func (o *PatchedAssetRequest) SetSerialNil(b bool)`

 SetSerialNil sets the value for Serial to be an explicit nil

### UnsetSerial
`func (o *PatchedAssetRequest) UnsetSerial()`

UnsetSerial ensures that no value is present for Serial, not even an explicit nil
### GetStatus

`func (o *PatchedAssetRequest) GetStatus() AssetStatus`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *PatchedAssetRequest) GetStatusOk() (*AssetStatus, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *PatchedAssetRequest) SetStatus(v AssetStatus)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *PatchedAssetRequest) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetDeviceType

`func (o *PatchedAssetRequest) GetDeviceType() AssetRequestDeviceType`

GetDeviceType returns the DeviceType field if non-nil, zero value otherwise.

### GetDeviceTypeOk

`func (o *PatchedAssetRequest) GetDeviceTypeOk() (*AssetRequestDeviceType, bool)`

GetDeviceTypeOk returns a tuple with the DeviceType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDeviceType

`func (o *PatchedAssetRequest) SetDeviceType(v AssetRequestDeviceType)`

SetDeviceType sets DeviceType field to given value.

### HasDeviceType

`func (o *PatchedAssetRequest) HasDeviceType() bool`

HasDeviceType returns a boolean if a field has been set.

### SetDeviceTypeNil

`func (o *PatchedAssetRequest) SetDeviceTypeNil(b bool)`

 SetDeviceTypeNil sets the value for DeviceType to be an explicit nil

### UnsetDeviceType
`func (o *PatchedAssetRequest) UnsetDeviceType()`

UnsetDeviceType ensures that no value is present for DeviceType, not even an explicit nil
### GetDevice

`func (o *PatchedAssetRequest) GetDevice() AssetRequestDevice`

GetDevice returns the Device field if non-nil, zero value otherwise.

### GetDeviceOk

`func (o *PatchedAssetRequest) GetDeviceOk() (*AssetRequestDevice, bool)`

GetDeviceOk returns a tuple with the Device field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDevice

`func (o *PatchedAssetRequest) SetDevice(v AssetRequestDevice)`

SetDevice sets Device field to given value.

### HasDevice

`func (o *PatchedAssetRequest) HasDevice() bool`

HasDevice returns a boolean if a field has been set.

### SetDeviceNil

`func (o *PatchedAssetRequest) SetDeviceNil(b bool)`

 SetDeviceNil sets the value for Device to be an explicit nil

### UnsetDevice
`func (o *PatchedAssetRequest) UnsetDevice()`

UnsetDevice ensures that no value is present for Device, not even an explicit nil
### GetModuleType

`func (o *PatchedAssetRequest) GetModuleType() AssetRequestModuleType`

GetModuleType returns the ModuleType field if non-nil, zero value otherwise.

### GetModuleTypeOk

`func (o *PatchedAssetRequest) GetModuleTypeOk() (*AssetRequestModuleType, bool)`

GetModuleTypeOk returns a tuple with the ModuleType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModuleType

`func (o *PatchedAssetRequest) SetModuleType(v AssetRequestModuleType)`

SetModuleType sets ModuleType field to given value.

### HasModuleType

`func (o *PatchedAssetRequest) HasModuleType() bool`

HasModuleType returns a boolean if a field has been set.

### SetModuleTypeNil

`func (o *PatchedAssetRequest) SetModuleTypeNil(b bool)`

 SetModuleTypeNil sets the value for ModuleType to be an explicit nil

### UnsetModuleType
`func (o *PatchedAssetRequest) UnsetModuleType()`

UnsetModuleType ensures that no value is present for ModuleType, not even an explicit nil
### GetModule

`func (o *PatchedAssetRequest) GetModule() AssetRequestModule`

GetModule returns the Module field if non-nil, zero value otherwise.

### GetModuleOk

`func (o *PatchedAssetRequest) GetModuleOk() (*AssetRequestModule, bool)`

GetModuleOk returns a tuple with the Module field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetModule

`func (o *PatchedAssetRequest) SetModule(v AssetRequestModule)`

SetModule sets Module field to given value.

### HasModule

`func (o *PatchedAssetRequest) HasModule() bool`

HasModule returns a boolean if a field has been set.

### SetModuleNil

`func (o *PatchedAssetRequest) SetModuleNil(b bool)`

 SetModuleNil sets the value for Module to be an explicit nil

### UnsetModule
`func (o *PatchedAssetRequest) UnsetModule()`

UnsetModule ensures that no value is present for Module, not even an explicit nil
### GetInventoryitemType

`func (o *PatchedAssetRequest) GetInventoryitemType() AssetRequestInventoryitemType`

GetInventoryitemType returns the InventoryitemType field if non-nil, zero value otherwise.

### GetInventoryitemTypeOk

`func (o *PatchedAssetRequest) GetInventoryitemTypeOk() (*AssetRequestInventoryitemType, bool)`

GetInventoryitemTypeOk returns a tuple with the InventoryitemType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInventoryitemType

`func (o *PatchedAssetRequest) SetInventoryitemType(v AssetRequestInventoryitemType)`

SetInventoryitemType sets InventoryitemType field to given value.

### HasInventoryitemType

`func (o *PatchedAssetRequest) HasInventoryitemType() bool`

HasInventoryitemType returns a boolean if a field has been set.

### SetInventoryitemTypeNil

`func (o *PatchedAssetRequest) SetInventoryitemTypeNil(b bool)`

 SetInventoryitemTypeNil sets the value for InventoryitemType to be an explicit nil

### UnsetInventoryitemType
`func (o *PatchedAssetRequest) UnsetInventoryitemType()`

UnsetInventoryitemType ensures that no value is present for InventoryitemType, not even an explicit nil
### GetInventoryitem

`func (o *PatchedAssetRequest) GetInventoryitem() AssetRequestInventoryitem`

GetInventoryitem returns the Inventoryitem field if non-nil, zero value otherwise.

### GetInventoryitemOk

`func (o *PatchedAssetRequest) GetInventoryitemOk() (*AssetRequestInventoryitem, bool)`

GetInventoryitemOk returns a tuple with the Inventoryitem field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInventoryitem

`func (o *PatchedAssetRequest) SetInventoryitem(v AssetRequestInventoryitem)`

SetInventoryitem sets Inventoryitem field to given value.

### HasInventoryitem

`func (o *PatchedAssetRequest) HasInventoryitem() bool`

HasInventoryitem returns a boolean if a field has been set.

### SetInventoryitemNil

`func (o *PatchedAssetRequest) SetInventoryitemNil(b bool)`

 SetInventoryitemNil sets the value for Inventoryitem to be an explicit nil

### UnsetInventoryitem
`func (o *PatchedAssetRequest) UnsetInventoryitem()`

UnsetInventoryitem ensures that no value is present for Inventoryitem, not even an explicit nil
### GetRackType

`func (o *PatchedAssetRequest) GetRackType() AssetRequestRackType`

GetRackType returns the RackType field if non-nil, zero value otherwise.

### GetRackTypeOk

`func (o *PatchedAssetRequest) GetRackTypeOk() (*AssetRequestRackType, bool)`

GetRackTypeOk returns a tuple with the RackType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRackType

`func (o *PatchedAssetRequest) SetRackType(v AssetRequestRackType)`

SetRackType sets RackType field to given value.

### HasRackType

`func (o *PatchedAssetRequest) HasRackType() bool`

HasRackType returns a boolean if a field has been set.

### SetRackTypeNil

`func (o *PatchedAssetRequest) SetRackTypeNil(b bool)`

 SetRackTypeNil sets the value for RackType to be an explicit nil

### UnsetRackType
`func (o *PatchedAssetRequest) UnsetRackType()`

UnsetRackType ensures that no value is present for RackType, not even an explicit nil
### GetRack

`func (o *PatchedAssetRequest) GetRack() AssetRequestRack`

GetRack returns the Rack field if non-nil, zero value otherwise.

### GetRackOk

`func (o *PatchedAssetRequest) GetRackOk() (*AssetRequestRack, bool)`

GetRackOk returns a tuple with the Rack field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRack

`func (o *PatchedAssetRequest) SetRack(v AssetRequestRack)`

SetRack sets Rack field to given value.

### HasRack

`func (o *PatchedAssetRequest) HasRack() bool`

HasRack returns a boolean if a field has been set.

### SetRackNil

`func (o *PatchedAssetRequest) SetRackNil(b bool)`

 SetRackNil sets the value for Rack to be an explicit nil

### UnsetRack
`func (o *PatchedAssetRequest) UnsetRack()`

UnsetRack ensures that no value is present for Rack, not even an explicit nil
### GetTenant

`func (o *PatchedAssetRequest) GetTenant() ASNRangeRequestTenant`

GetTenant returns the Tenant field if non-nil, zero value otherwise.

### GetTenantOk

`func (o *PatchedAssetRequest) GetTenantOk() (*ASNRangeRequestTenant, bool)`

GetTenantOk returns a tuple with the Tenant field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenant

`func (o *PatchedAssetRequest) SetTenant(v ASNRangeRequestTenant)`

SetTenant sets Tenant field to given value.

### HasTenant

`func (o *PatchedAssetRequest) HasTenant() bool`

HasTenant returns a boolean if a field has been set.

### SetTenantNil

`func (o *PatchedAssetRequest) SetTenantNil(b bool)`

 SetTenantNil sets the value for Tenant to be an explicit nil

### UnsetTenant
`func (o *PatchedAssetRequest) UnsetTenant()`

UnsetTenant ensures that no value is present for Tenant, not even an explicit nil
### GetContact

`func (o *PatchedAssetRequest) GetContact() AssetRequestContact`

GetContact returns the Contact field if non-nil, zero value otherwise.

### GetContactOk

`func (o *PatchedAssetRequest) GetContactOk() (*AssetRequestContact, bool)`

GetContactOk returns a tuple with the Contact field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContact

`func (o *PatchedAssetRequest) SetContact(v AssetRequestContact)`

SetContact sets Contact field to given value.

### HasContact

`func (o *PatchedAssetRequest) HasContact() bool`

HasContact returns a boolean if a field has been set.

### SetContactNil

`func (o *PatchedAssetRequest) SetContactNil(b bool)`

 SetContactNil sets the value for Contact to be an explicit nil

### UnsetContact
`func (o *PatchedAssetRequest) UnsetContact()`

UnsetContact ensures that no value is present for Contact, not even an explicit nil
### GetStorageLocation

`func (o *PatchedAssetRequest) GetStorageLocation() AssetRequestStorageLocation`

GetStorageLocation returns the StorageLocation field if non-nil, zero value otherwise.

### GetStorageLocationOk

`func (o *PatchedAssetRequest) GetStorageLocationOk() (*AssetRequestStorageLocation, bool)`

GetStorageLocationOk returns a tuple with the StorageLocation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStorageLocation

`func (o *PatchedAssetRequest) SetStorageLocation(v AssetRequestStorageLocation)`

SetStorageLocation sets StorageLocation field to given value.

### HasStorageLocation

`func (o *PatchedAssetRequest) HasStorageLocation() bool`

HasStorageLocation returns a boolean if a field has been set.

### SetStorageLocationNil

`func (o *PatchedAssetRequest) SetStorageLocationNil(b bool)`

 SetStorageLocationNil sets the value for StorageLocation to be an explicit nil

### UnsetStorageLocation
`func (o *PatchedAssetRequest) UnsetStorageLocation()`

UnsetStorageLocation ensures that no value is present for StorageLocation, not even an explicit nil
### GetOwningTenant

`func (o *PatchedAssetRequest) GetOwningTenant() ASNRangeRequestTenant`

GetOwningTenant returns the OwningTenant field if non-nil, zero value otherwise.

### GetOwningTenantOk

`func (o *PatchedAssetRequest) GetOwningTenantOk() (*ASNRangeRequestTenant, bool)`

GetOwningTenantOk returns a tuple with the OwningTenant field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwningTenant

`func (o *PatchedAssetRequest) SetOwningTenant(v ASNRangeRequestTenant)`

SetOwningTenant sets OwningTenant field to given value.

### HasOwningTenant

`func (o *PatchedAssetRequest) HasOwningTenant() bool`

HasOwningTenant returns a boolean if a field has been set.

### SetOwningTenantNil

`func (o *PatchedAssetRequest) SetOwningTenantNil(b bool)`

 SetOwningTenantNil sets the value for OwningTenant to be an explicit nil

### UnsetOwningTenant
`func (o *PatchedAssetRequest) UnsetOwningTenant()`

UnsetOwningTenant ensures that no value is present for OwningTenant, not even an explicit nil
### GetDelivery

`func (o *PatchedAssetRequest) GetDelivery() AssetRequestDelivery`

GetDelivery returns the Delivery field if non-nil, zero value otherwise.

### GetDeliveryOk

`func (o *PatchedAssetRequest) GetDeliveryOk() (*AssetRequestDelivery, bool)`

GetDeliveryOk returns a tuple with the Delivery field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDelivery

`func (o *PatchedAssetRequest) SetDelivery(v AssetRequestDelivery)`

SetDelivery sets Delivery field to given value.

### HasDelivery

`func (o *PatchedAssetRequest) HasDelivery() bool`

HasDelivery returns a boolean if a field has been set.

### SetDeliveryNil

`func (o *PatchedAssetRequest) SetDeliveryNil(b bool)`

 SetDeliveryNil sets the value for Delivery to be an explicit nil

### UnsetDelivery
`func (o *PatchedAssetRequest) UnsetDelivery()`

UnsetDelivery ensures that no value is present for Delivery, not even an explicit nil
### GetPurchase

`func (o *PatchedAssetRequest) GetPurchase() AssetRequestPurchase`

GetPurchase returns the Purchase field if non-nil, zero value otherwise.

### GetPurchaseOk

`func (o *PatchedAssetRequest) GetPurchaseOk() (*AssetRequestPurchase, bool)`

GetPurchaseOk returns a tuple with the Purchase field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPurchase

`func (o *PatchedAssetRequest) SetPurchase(v AssetRequestPurchase)`

SetPurchase sets Purchase field to given value.

### HasPurchase

`func (o *PatchedAssetRequest) HasPurchase() bool`

HasPurchase returns a boolean if a field has been set.

### SetPurchaseNil

`func (o *PatchedAssetRequest) SetPurchaseNil(b bool)`

 SetPurchaseNil sets the value for Purchase to be an explicit nil

### UnsetPurchase
`func (o *PatchedAssetRequest) UnsetPurchase()`

UnsetPurchase ensures that no value is present for Purchase, not even an explicit nil
### GetWarrantyStart

`func (o *PatchedAssetRequest) GetWarrantyStart() string`

GetWarrantyStart returns the WarrantyStart field if non-nil, zero value otherwise.

### GetWarrantyStartOk

`func (o *PatchedAssetRequest) GetWarrantyStartOk() (*string, bool)`

GetWarrantyStartOk returns a tuple with the WarrantyStart field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarrantyStart

`func (o *PatchedAssetRequest) SetWarrantyStart(v string)`

SetWarrantyStart sets WarrantyStart field to given value.

### HasWarrantyStart

`func (o *PatchedAssetRequest) HasWarrantyStart() bool`

HasWarrantyStart returns a boolean if a field has been set.

### SetWarrantyStartNil

`func (o *PatchedAssetRequest) SetWarrantyStartNil(b bool)`

 SetWarrantyStartNil sets the value for WarrantyStart to be an explicit nil

### UnsetWarrantyStart
`func (o *PatchedAssetRequest) UnsetWarrantyStart()`

UnsetWarrantyStart ensures that no value is present for WarrantyStart, not even an explicit nil
### GetWarrantyEnd

`func (o *PatchedAssetRequest) GetWarrantyEnd() string`

GetWarrantyEnd returns the WarrantyEnd field if non-nil, zero value otherwise.

### GetWarrantyEndOk

`func (o *PatchedAssetRequest) GetWarrantyEndOk() (*string, bool)`

GetWarrantyEndOk returns a tuple with the WarrantyEnd field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWarrantyEnd

`func (o *PatchedAssetRequest) SetWarrantyEnd(v string)`

SetWarrantyEnd sets WarrantyEnd field to given value.

### HasWarrantyEnd

`func (o *PatchedAssetRequest) HasWarrantyEnd() bool`

HasWarrantyEnd returns a boolean if a field has been set.

### SetWarrantyEndNil

`func (o *PatchedAssetRequest) SetWarrantyEndNil(b bool)`

 SetWarrantyEndNil sets the value for WarrantyEnd to be an explicit nil

### UnsetWarrantyEnd
`func (o *PatchedAssetRequest) UnsetWarrantyEnd()`

UnsetWarrantyEnd ensures that no value is present for WarrantyEnd, not even an explicit nil
### GetOwner

`func (o *PatchedAssetRequest) GetOwner() ASNRangeRequestOwner`

GetOwner returns the Owner field if non-nil, zero value otherwise.

### GetOwnerOk

`func (o *PatchedAssetRequest) GetOwnerOk() (*ASNRangeRequestOwner, bool)`

GetOwnerOk returns a tuple with the Owner field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwner

`func (o *PatchedAssetRequest) SetOwner(v ASNRangeRequestOwner)`

SetOwner sets Owner field to given value.

### HasOwner

`func (o *PatchedAssetRequest) HasOwner() bool`

HasOwner returns a boolean if a field has been set.

### SetOwnerNil

`func (o *PatchedAssetRequest) SetOwnerNil(b bool)`

 SetOwnerNil sets the value for Owner to be an explicit nil

### UnsetOwner
`func (o *PatchedAssetRequest) UnsetOwner()`

UnsetOwner ensures that no value is present for Owner, not even an explicit nil
### GetComments

`func (o *PatchedAssetRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PatchedAssetRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PatchedAssetRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PatchedAssetRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *PatchedAssetRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PatchedAssetRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PatchedAssetRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PatchedAssetRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *PatchedAssetRequest) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *PatchedAssetRequest) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *PatchedAssetRequest) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *PatchedAssetRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


