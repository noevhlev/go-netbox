# PatchedHardwareLifecycleRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AssignedObjectType** | Pointer to **string** |  | [optional] 
**AssignedObjectId** | Pointer to **NullableInt64** |  | [optional] 
**EndOfSale** | Pointer to **string** |  | [optional] 
**EndOfMaintenance** | Pointer to **string** |  | [optional] 
**EndOfSecurity** | Pointer to **string** |  | [optional] 
**LastContractAttach** | Pointer to **string** |  | [optional] 
**LastContractRenewal** | Pointer to **string** |  | [optional] 
**EndOfSupport** | Pointer to **string** |  | [optional] 
**Notice** | Pointer to **NullableString** |  | [optional] 
**Documentation** | Pointer to **NullableString** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 

## Methods

### NewPatchedHardwareLifecycleRequest

`func NewPatchedHardwareLifecycleRequest() *PatchedHardwareLifecycleRequest`

NewPatchedHardwareLifecycleRequest instantiates a new PatchedHardwareLifecycleRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedHardwareLifecycleRequestWithDefaults

`func NewPatchedHardwareLifecycleRequestWithDefaults() *PatchedHardwareLifecycleRequest`

NewPatchedHardwareLifecycleRequestWithDefaults instantiates a new PatchedHardwareLifecycleRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAssignedObjectType

`func (o *PatchedHardwareLifecycleRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *PatchedHardwareLifecycleRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *PatchedHardwareLifecycleRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.

### HasAssignedObjectType

`func (o *PatchedHardwareLifecycleRequest) HasAssignedObjectType() bool`

HasAssignedObjectType returns a boolean if a field has been set.

### GetAssignedObjectId

`func (o *PatchedHardwareLifecycleRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *PatchedHardwareLifecycleRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *PatchedHardwareLifecycleRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.

### HasAssignedObjectId

`func (o *PatchedHardwareLifecycleRequest) HasAssignedObjectId() bool`

HasAssignedObjectId returns a boolean if a field has been set.

### SetAssignedObjectIdNil

`func (o *PatchedHardwareLifecycleRequest) SetAssignedObjectIdNil(b bool)`

 SetAssignedObjectIdNil sets the value for AssignedObjectId to be an explicit nil

### UnsetAssignedObjectId
`func (o *PatchedHardwareLifecycleRequest) UnsetAssignedObjectId()`

UnsetAssignedObjectId ensures that no value is present for AssignedObjectId, not even an explicit nil
### GetEndOfSale

`func (o *PatchedHardwareLifecycleRequest) GetEndOfSale() string`

GetEndOfSale returns the EndOfSale field if non-nil, zero value otherwise.

### GetEndOfSaleOk

`func (o *PatchedHardwareLifecycleRequest) GetEndOfSaleOk() (*string, bool)`

GetEndOfSaleOk returns a tuple with the EndOfSale field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndOfSale

`func (o *PatchedHardwareLifecycleRequest) SetEndOfSale(v string)`

SetEndOfSale sets EndOfSale field to given value.

### HasEndOfSale

`func (o *PatchedHardwareLifecycleRequest) HasEndOfSale() bool`

HasEndOfSale returns a boolean if a field has been set.

### GetEndOfMaintenance

`func (o *PatchedHardwareLifecycleRequest) GetEndOfMaintenance() string`

GetEndOfMaintenance returns the EndOfMaintenance field if non-nil, zero value otherwise.

### GetEndOfMaintenanceOk

`func (o *PatchedHardwareLifecycleRequest) GetEndOfMaintenanceOk() (*string, bool)`

GetEndOfMaintenanceOk returns a tuple with the EndOfMaintenance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndOfMaintenance

`func (o *PatchedHardwareLifecycleRequest) SetEndOfMaintenance(v string)`

SetEndOfMaintenance sets EndOfMaintenance field to given value.

### HasEndOfMaintenance

`func (o *PatchedHardwareLifecycleRequest) HasEndOfMaintenance() bool`

HasEndOfMaintenance returns a boolean if a field has been set.

### GetEndOfSecurity

`func (o *PatchedHardwareLifecycleRequest) GetEndOfSecurity() string`

GetEndOfSecurity returns the EndOfSecurity field if non-nil, zero value otherwise.

### GetEndOfSecurityOk

`func (o *PatchedHardwareLifecycleRequest) GetEndOfSecurityOk() (*string, bool)`

GetEndOfSecurityOk returns a tuple with the EndOfSecurity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndOfSecurity

`func (o *PatchedHardwareLifecycleRequest) SetEndOfSecurity(v string)`

SetEndOfSecurity sets EndOfSecurity field to given value.

### HasEndOfSecurity

`func (o *PatchedHardwareLifecycleRequest) HasEndOfSecurity() bool`

HasEndOfSecurity returns a boolean if a field has been set.

### GetLastContractAttach

`func (o *PatchedHardwareLifecycleRequest) GetLastContractAttach() string`

GetLastContractAttach returns the LastContractAttach field if non-nil, zero value otherwise.

### GetLastContractAttachOk

`func (o *PatchedHardwareLifecycleRequest) GetLastContractAttachOk() (*string, bool)`

GetLastContractAttachOk returns a tuple with the LastContractAttach field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastContractAttach

`func (o *PatchedHardwareLifecycleRequest) SetLastContractAttach(v string)`

SetLastContractAttach sets LastContractAttach field to given value.

### HasLastContractAttach

`func (o *PatchedHardwareLifecycleRequest) HasLastContractAttach() bool`

HasLastContractAttach returns a boolean if a field has been set.

### GetLastContractRenewal

`func (o *PatchedHardwareLifecycleRequest) GetLastContractRenewal() string`

GetLastContractRenewal returns the LastContractRenewal field if non-nil, zero value otherwise.

### GetLastContractRenewalOk

`func (o *PatchedHardwareLifecycleRequest) GetLastContractRenewalOk() (*string, bool)`

GetLastContractRenewalOk returns a tuple with the LastContractRenewal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastContractRenewal

`func (o *PatchedHardwareLifecycleRequest) SetLastContractRenewal(v string)`

SetLastContractRenewal sets LastContractRenewal field to given value.

### HasLastContractRenewal

`func (o *PatchedHardwareLifecycleRequest) HasLastContractRenewal() bool`

HasLastContractRenewal returns a boolean if a field has been set.

### GetEndOfSupport

`func (o *PatchedHardwareLifecycleRequest) GetEndOfSupport() string`

GetEndOfSupport returns the EndOfSupport field if non-nil, zero value otherwise.

### GetEndOfSupportOk

`func (o *PatchedHardwareLifecycleRequest) GetEndOfSupportOk() (*string, bool)`

GetEndOfSupportOk returns a tuple with the EndOfSupport field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndOfSupport

`func (o *PatchedHardwareLifecycleRequest) SetEndOfSupport(v string)`

SetEndOfSupport sets EndOfSupport field to given value.

### HasEndOfSupport

`func (o *PatchedHardwareLifecycleRequest) HasEndOfSupport() bool`

HasEndOfSupport returns a boolean if a field has been set.

### GetNotice

`func (o *PatchedHardwareLifecycleRequest) GetNotice() string`

GetNotice returns the Notice field if non-nil, zero value otherwise.

### GetNoticeOk

`func (o *PatchedHardwareLifecycleRequest) GetNoticeOk() (*string, bool)`

GetNoticeOk returns a tuple with the Notice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotice

`func (o *PatchedHardwareLifecycleRequest) SetNotice(v string)`

SetNotice sets Notice field to given value.

### HasNotice

`func (o *PatchedHardwareLifecycleRequest) HasNotice() bool`

HasNotice returns a boolean if a field has been set.

### SetNoticeNil

`func (o *PatchedHardwareLifecycleRequest) SetNoticeNil(b bool)`

 SetNoticeNil sets the value for Notice to be an explicit nil

### UnsetNotice
`func (o *PatchedHardwareLifecycleRequest) UnsetNotice()`

UnsetNotice ensures that no value is present for Notice, not even an explicit nil
### GetDocumentation

`func (o *PatchedHardwareLifecycleRequest) GetDocumentation() string`

GetDocumentation returns the Documentation field if non-nil, zero value otherwise.

### GetDocumentationOk

`func (o *PatchedHardwareLifecycleRequest) GetDocumentationOk() (*string, bool)`

GetDocumentationOk returns a tuple with the Documentation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDocumentation

`func (o *PatchedHardwareLifecycleRequest) SetDocumentation(v string)`

SetDocumentation sets Documentation field to given value.

### HasDocumentation

`func (o *PatchedHardwareLifecycleRequest) HasDocumentation() bool`

HasDocumentation returns a boolean if a field has been set.

### SetDocumentationNil

`func (o *PatchedHardwareLifecycleRequest) SetDocumentationNil(b bool)`

 SetDocumentationNil sets the value for Documentation to be an explicit nil

### UnsetDocumentation
`func (o *PatchedHardwareLifecycleRequest) UnsetDocumentation()`

UnsetDocumentation ensures that no value is present for Documentation, not even an explicit nil
### GetDescription

`func (o *PatchedHardwareLifecycleRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PatchedHardwareLifecycleRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PatchedHardwareLifecycleRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PatchedHardwareLifecycleRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *PatchedHardwareLifecycleRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PatchedHardwareLifecycleRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PatchedHardwareLifecycleRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PatchedHardwareLifecycleRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


