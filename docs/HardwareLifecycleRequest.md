# HardwareLifecycleRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AssignedObjectType** | **string** |  | 
**AssignedObjectId** | Pointer to **NullableInt64** |  | [optional] 
**EndOfSale** | Pointer to **NullableString** |  | [optional] 
**EndOfMaintenance** | Pointer to **NullableString** |  | [optional] 
**EndOfSecurity** | Pointer to **NullableString** |  | [optional] 
**LastContractAttach** | Pointer to **NullableString** |  | [optional] 
**LastContractRenewal** | Pointer to **NullableString** |  | [optional] 
**EndOfSupport** | Pointer to **NullableString** |  | [optional] 
**Notice** | Pointer to **NullableString** |  | [optional] 
**Documentation** | Pointer to **NullableString** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 

## Methods

### NewHardwareLifecycleRequest

`func NewHardwareLifecycleRequest(assignedObjectType string, ) *HardwareLifecycleRequest`

NewHardwareLifecycleRequest instantiates a new HardwareLifecycleRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewHardwareLifecycleRequestWithDefaults

`func NewHardwareLifecycleRequestWithDefaults() *HardwareLifecycleRequest`

NewHardwareLifecycleRequestWithDefaults instantiates a new HardwareLifecycleRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAssignedObjectType

`func (o *HardwareLifecycleRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *HardwareLifecycleRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *HardwareLifecycleRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.


### GetAssignedObjectId

`func (o *HardwareLifecycleRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *HardwareLifecycleRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *HardwareLifecycleRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.

### HasAssignedObjectId

`func (o *HardwareLifecycleRequest) HasAssignedObjectId() bool`

HasAssignedObjectId returns a boolean if a field has been set.

### SetAssignedObjectIdNil

`func (o *HardwareLifecycleRequest) SetAssignedObjectIdNil(b bool)`

 SetAssignedObjectIdNil sets the value for AssignedObjectId to be an explicit nil

### UnsetAssignedObjectId
`func (o *HardwareLifecycleRequest) UnsetAssignedObjectId()`

UnsetAssignedObjectId ensures that no value is present for AssignedObjectId, not even an explicit nil
### GetEndOfSale

`func (o *HardwareLifecycleRequest) GetEndOfSale() string`

GetEndOfSale returns the EndOfSale field if non-nil, zero value otherwise.

### GetEndOfSaleOk

`func (o *HardwareLifecycleRequest) GetEndOfSaleOk() (*string, bool)`

GetEndOfSaleOk returns a tuple with the EndOfSale field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndOfSale

`func (o *HardwareLifecycleRequest) SetEndOfSale(v string)`

SetEndOfSale sets EndOfSale field to given value.

### HasEndOfSale

`func (o *HardwareLifecycleRequest) HasEndOfSale() bool`

HasEndOfSale returns a boolean if a field has been set.

### SetEndOfSaleNil

`func (o *HardwareLifecycleRequest) SetEndOfSaleNil(b bool)`

 SetEndOfSaleNil sets the value for EndOfSale to be an explicit nil

### UnsetEndOfSale
`func (o *HardwareLifecycleRequest) UnsetEndOfSale()`

UnsetEndOfSale ensures that no value is present for EndOfSale, not even an explicit nil
### GetEndOfMaintenance

`func (o *HardwareLifecycleRequest) GetEndOfMaintenance() string`

GetEndOfMaintenance returns the EndOfMaintenance field if non-nil, zero value otherwise.

### GetEndOfMaintenanceOk

`func (o *HardwareLifecycleRequest) GetEndOfMaintenanceOk() (*string, bool)`

GetEndOfMaintenanceOk returns a tuple with the EndOfMaintenance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndOfMaintenance

`func (o *HardwareLifecycleRequest) SetEndOfMaintenance(v string)`

SetEndOfMaintenance sets EndOfMaintenance field to given value.

### HasEndOfMaintenance

`func (o *HardwareLifecycleRequest) HasEndOfMaintenance() bool`

HasEndOfMaintenance returns a boolean if a field has been set.

### SetEndOfMaintenanceNil

`func (o *HardwareLifecycleRequest) SetEndOfMaintenanceNil(b bool)`

 SetEndOfMaintenanceNil sets the value for EndOfMaintenance to be an explicit nil

### UnsetEndOfMaintenance
`func (o *HardwareLifecycleRequest) UnsetEndOfMaintenance()`

UnsetEndOfMaintenance ensures that no value is present for EndOfMaintenance, not even an explicit nil
### GetEndOfSecurity

`func (o *HardwareLifecycleRequest) GetEndOfSecurity() string`

GetEndOfSecurity returns the EndOfSecurity field if non-nil, zero value otherwise.

### GetEndOfSecurityOk

`func (o *HardwareLifecycleRequest) GetEndOfSecurityOk() (*string, bool)`

GetEndOfSecurityOk returns a tuple with the EndOfSecurity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndOfSecurity

`func (o *HardwareLifecycleRequest) SetEndOfSecurity(v string)`

SetEndOfSecurity sets EndOfSecurity field to given value.

### HasEndOfSecurity

`func (o *HardwareLifecycleRequest) HasEndOfSecurity() bool`

HasEndOfSecurity returns a boolean if a field has been set.

### SetEndOfSecurityNil

`func (o *HardwareLifecycleRequest) SetEndOfSecurityNil(b bool)`

 SetEndOfSecurityNil sets the value for EndOfSecurity to be an explicit nil

### UnsetEndOfSecurity
`func (o *HardwareLifecycleRequest) UnsetEndOfSecurity()`

UnsetEndOfSecurity ensures that no value is present for EndOfSecurity, not even an explicit nil
### GetLastContractAttach

`func (o *HardwareLifecycleRequest) GetLastContractAttach() string`

GetLastContractAttach returns the LastContractAttach field if non-nil, zero value otherwise.

### GetLastContractAttachOk

`func (o *HardwareLifecycleRequest) GetLastContractAttachOk() (*string, bool)`

GetLastContractAttachOk returns a tuple with the LastContractAttach field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastContractAttach

`func (o *HardwareLifecycleRequest) SetLastContractAttach(v string)`

SetLastContractAttach sets LastContractAttach field to given value.

### HasLastContractAttach

`func (o *HardwareLifecycleRequest) HasLastContractAttach() bool`

HasLastContractAttach returns a boolean if a field has been set.

### SetLastContractAttachNil

`func (o *HardwareLifecycleRequest) SetLastContractAttachNil(b bool)`

 SetLastContractAttachNil sets the value for LastContractAttach to be an explicit nil

### UnsetLastContractAttach
`func (o *HardwareLifecycleRequest) UnsetLastContractAttach()`

UnsetLastContractAttach ensures that no value is present for LastContractAttach, not even an explicit nil
### GetLastContractRenewal

`func (o *HardwareLifecycleRequest) GetLastContractRenewal() string`

GetLastContractRenewal returns the LastContractRenewal field if non-nil, zero value otherwise.

### GetLastContractRenewalOk

`func (o *HardwareLifecycleRequest) GetLastContractRenewalOk() (*string, bool)`

GetLastContractRenewalOk returns a tuple with the LastContractRenewal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastContractRenewal

`func (o *HardwareLifecycleRequest) SetLastContractRenewal(v string)`

SetLastContractRenewal sets LastContractRenewal field to given value.

### HasLastContractRenewal

`func (o *HardwareLifecycleRequest) HasLastContractRenewal() bool`

HasLastContractRenewal returns a boolean if a field has been set.

### SetLastContractRenewalNil

`func (o *HardwareLifecycleRequest) SetLastContractRenewalNil(b bool)`

 SetLastContractRenewalNil sets the value for LastContractRenewal to be an explicit nil

### UnsetLastContractRenewal
`func (o *HardwareLifecycleRequest) UnsetLastContractRenewal()`

UnsetLastContractRenewal ensures that no value is present for LastContractRenewal, not even an explicit nil
### GetEndOfSupport

`func (o *HardwareLifecycleRequest) GetEndOfSupport() string`

GetEndOfSupport returns the EndOfSupport field if non-nil, zero value otherwise.

### GetEndOfSupportOk

`func (o *HardwareLifecycleRequest) GetEndOfSupportOk() (*string, bool)`

GetEndOfSupportOk returns a tuple with the EndOfSupport field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndOfSupport

`func (o *HardwareLifecycleRequest) SetEndOfSupport(v string)`

SetEndOfSupport sets EndOfSupport field to given value.

### HasEndOfSupport

`func (o *HardwareLifecycleRequest) HasEndOfSupport() bool`

HasEndOfSupport returns a boolean if a field has been set.

### SetEndOfSupportNil

`func (o *HardwareLifecycleRequest) SetEndOfSupportNil(b bool)`

 SetEndOfSupportNil sets the value for EndOfSupport to be an explicit nil

### UnsetEndOfSupport
`func (o *HardwareLifecycleRequest) UnsetEndOfSupport()`

UnsetEndOfSupport ensures that no value is present for EndOfSupport, not even an explicit nil
### GetNotice

`func (o *HardwareLifecycleRequest) GetNotice() string`

GetNotice returns the Notice field if non-nil, zero value otherwise.

### GetNoticeOk

`func (o *HardwareLifecycleRequest) GetNoticeOk() (*string, bool)`

GetNoticeOk returns a tuple with the Notice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotice

`func (o *HardwareLifecycleRequest) SetNotice(v string)`

SetNotice sets Notice field to given value.

### HasNotice

`func (o *HardwareLifecycleRequest) HasNotice() bool`

HasNotice returns a boolean if a field has been set.

### SetNoticeNil

`func (o *HardwareLifecycleRequest) SetNoticeNil(b bool)`

 SetNoticeNil sets the value for Notice to be an explicit nil

### UnsetNotice
`func (o *HardwareLifecycleRequest) UnsetNotice()`

UnsetNotice ensures that no value is present for Notice, not even an explicit nil
### GetDocumentation

`func (o *HardwareLifecycleRequest) GetDocumentation() string`

GetDocumentation returns the Documentation field if non-nil, zero value otherwise.

### GetDocumentationOk

`func (o *HardwareLifecycleRequest) GetDocumentationOk() (*string, bool)`

GetDocumentationOk returns a tuple with the Documentation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDocumentation

`func (o *HardwareLifecycleRequest) SetDocumentation(v string)`

SetDocumentation sets Documentation field to given value.

### HasDocumentation

`func (o *HardwareLifecycleRequest) HasDocumentation() bool`

HasDocumentation returns a boolean if a field has been set.

### SetDocumentationNil

`func (o *HardwareLifecycleRequest) SetDocumentationNil(b bool)`

 SetDocumentationNil sets the value for Documentation to be an explicit nil

### UnsetDocumentation
`func (o *HardwareLifecycleRequest) UnsetDocumentation()`

UnsetDocumentation ensures that no value is present for Documentation, not even an explicit nil
### GetDescription

`func (o *HardwareLifecycleRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *HardwareLifecycleRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *HardwareLifecycleRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *HardwareLifecycleRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *HardwareLifecycleRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *HardwareLifecycleRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *HardwareLifecycleRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *HardwareLifecycleRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *HardwareLifecycleRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *HardwareLifecycleRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *HardwareLifecycleRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *HardwareLifecycleRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *HardwareLifecycleRequest) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *HardwareLifecycleRequest) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *HardwareLifecycleRequest) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *HardwareLifecycleRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


