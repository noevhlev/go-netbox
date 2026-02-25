# HardwareLifecycle

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Url** | **string** |  | [readonly] 
**Id** | **int32** |  | [readonly] 
**Display** | **string** |  | [readonly] 
**AssignedObjectType** | **string** |  | 
**AssignedObjectId** | Pointer to **NullableInt64** |  | [optional] 
**EndOfSale** | **string** |  | 
**EndOfMaintenance** | Pointer to **string** |  | [optional] 
**EndOfSecurity** | Pointer to **string** |  | [optional] 
**LastContractAttach** | Pointer to **string** |  | [optional] 
**LastContractRenewal** | Pointer to **string** |  | [optional] 
**EndOfSupport** | **string** |  | 
**Notice** | Pointer to **NullableString** |  | [optional] 
**Documentation** | Pointer to **NullableString** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 

## Methods

### NewHardwareLifecycle

`func NewHardwareLifecycle(url string, id int32, display string, assignedObjectType string, endOfSale string, endOfSupport string, ) *HardwareLifecycle`

NewHardwareLifecycle instantiates a new HardwareLifecycle object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewHardwareLifecycleWithDefaults

`func NewHardwareLifecycleWithDefaults() *HardwareLifecycle`

NewHardwareLifecycleWithDefaults instantiates a new HardwareLifecycle object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUrl

`func (o *HardwareLifecycle) GetUrl() string`

GetUrl returns the Url field if non-nil, zero value otherwise.

### GetUrlOk

`func (o *HardwareLifecycle) GetUrlOk() (*string, bool)`

GetUrlOk returns a tuple with the Url field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUrl

`func (o *HardwareLifecycle) SetUrl(v string)`

SetUrl sets Url field to given value.


### GetId

`func (o *HardwareLifecycle) GetId() int32`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *HardwareLifecycle) GetIdOk() (*int32, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *HardwareLifecycle) SetId(v int32)`

SetId sets Id field to given value.


### GetDisplay

`func (o *HardwareLifecycle) GetDisplay() string`

GetDisplay returns the Display field if non-nil, zero value otherwise.

### GetDisplayOk

`func (o *HardwareLifecycle) GetDisplayOk() (*string, bool)`

GetDisplayOk returns a tuple with the Display field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDisplay

`func (o *HardwareLifecycle) SetDisplay(v string)`

SetDisplay sets Display field to given value.


### GetAssignedObjectType

`func (o *HardwareLifecycle) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *HardwareLifecycle) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *HardwareLifecycle) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.


### GetAssignedObjectId

`func (o *HardwareLifecycle) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *HardwareLifecycle) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *HardwareLifecycle) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.

### HasAssignedObjectId

`func (o *HardwareLifecycle) HasAssignedObjectId() bool`

HasAssignedObjectId returns a boolean if a field has been set.

### SetAssignedObjectIdNil

`func (o *HardwareLifecycle) SetAssignedObjectIdNil(b bool)`

 SetAssignedObjectIdNil sets the value for AssignedObjectId to be an explicit nil

### UnsetAssignedObjectId
`func (o *HardwareLifecycle) UnsetAssignedObjectId()`

UnsetAssignedObjectId ensures that no value is present for AssignedObjectId, not even an explicit nil
### GetEndOfSale

`func (o *HardwareLifecycle) GetEndOfSale() string`

GetEndOfSale returns the EndOfSale field if non-nil, zero value otherwise.

### GetEndOfSaleOk

`func (o *HardwareLifecycle) GetEndOfSaleOk() (*string, bool)`

GetEndOfSaleOk returns a tuple with the EndOfSale field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndOfSale

`func (o *HardwareLifecycle) SetEndOfSale(v string)`

SetEndOfSale sets EndOfSale field to given value.


### GetEndOfMaintenance

`func (o *HardwareLifecycle) GetEndOfMaintenance() string`

GetEndOfMaintenance returns the EndOfMaintenance field if non-nil, zero value otherwise.

### GetEndOfMaintenanceOk

`func (o *HardwareLifecycle) GetEndOfMaintenanceOk() (*string, bool)`

GetEndOfMaintenanceOk returns a tuple with the EndOfMaintenance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndOfMaintenance

`func (o *HardwareLifecycle) SetEndOfMaintenance(v string)`

SetEndOfMaintenance sets EndOfMaintenance field to given value.

### HasEndOfMaintenance

`func (o *HardwareLifecycle) HasEndOfMaintenance() bool`

HasEndOfMaintenance returns a boolean if a field has been set.

### GetEndOfSecurity

`func (o *HardwareLifecycle) GetEndOfSecurity() string`

GetEndOfSecurity returns the EndOfSecurity field if non-nil, zero value otherwise.

### GetEndOfSecurityOk

`func (o *HardwareLifecycle) GetEndOfSecurityOk() (*string, bool)`

GetEndOfSecurityOk returns a tuple with the EndOfSecurity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndOfSecurity

`func (o *HardwareLifecycle) SetEndOfSecurity(v string)`

SetEndOfSecurity sets EndOfSecurity field to given value.

### HasEndOfSecurity

`func (o *HardwareLifecycle) HasEndOfSecurity() bool`

HasEndOfSecurity returns a boolean if a field has been set.

### GetLastContractAttach

`func (o *HardwareLifecycle) GetLastContractAttach() string`

GetLastContractAttach returns the LastContractAttach field if non-nil, zero value otherwise.

### GetLastContractAttachOk

`func (o *HardwareLifecycle) GetLastContractAttachOk() (*string, bool)`

GetLastContractAttachOk returns a tuple with the LastContractAttach field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastContractAttach

`func (o *HardwareLifecycle) SetLastContractAttach(v string)`

SetLastContractAttach sets LastContractAttach field to given value.

### HasLastContractAttach

`func (o *HardwareLifecycle) HasLastContractAttach() bool`

HasLastContractAttach returns a boolean if a field has been set.

### GetLastContractRenewal

`func (o *HardwareLifecycle) GetLastContractRenewal() string`

GetLastContractRenewal returns the LastContractRenewal field if non-nil, zero value otherwise.

### GetLastContractRenewalOk

`func (o *HardwareLifecycle) GetLastContractRenewalOk() (*string, bool)`

GetLastContractRenewalOk returns a tuple with the LastContractRenewal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastContractRenewal

`func (o *HardwareLifecycle) SetLastContractRenewal(v string)`

SetLastContractRenewal sets LastContractRenewal field to given value.

### HasLastContractRenewal

`func (o *HardwareLifecycle) HasLastContractRenewal() bool`

HasLastContractRenewal returns a boolean if a field has been set.

### GetEndOfSupport

`func (o *HardwareLifecycle) GetEndOfSupport() string`

GetEndOfSupport returns the EndOfSupport field if non-nil, zero value otherwise.

### GetEndOfSupportOk

`func (o *HardwareLifecycle) GetEndOfSupportOk() (*string, bool)`

GetEndOfSupportOk returns a tuple with the EndOfSupport field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndOfSupport

`func (o *HardwareLifecycle) SetEndOfSupport(v string)`

SetEndOfSupport sets EndOfSupport field to given value.


### GetNotice

`func (o *HardwareLifecycle) GetNotice() string`

GetNotice returns the Notice field if non-nil, zero value otherwise.

### GetNoticeOk

`func (o *HardwareLifecycle) GetNoticeOk() (*string, bool)`

GetNoticeOk returns a tuple with the Notice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotice

`func (o *HardwareLifecycle) SetNotice(v string)`

SetNotice sets Notice field to given value.

### HasNotice

`func (o *HardwareLifecycle) HasNotice() bool`

HasNotice returns a boolean if a field has been set.

### SetNoticeNil

`func (o *HardwareLifecycle) SetNoticeNil(b bool)`

 SetNoticeNil sets the value for Notice to be an explicit nil

### UnsetNotice
`func (o *HardwareLifecycle) UnsetNotice()`

UnsetNotice ensures that no value is present for Notice, not even an explicit nil
### GetDocumentation

`func (o *HardwareLifecycle) GetDocumentation() string`

GetDocumentation returns the Documentation field if non-nil, zero value otherwise.

### GetDocumentationOk

`func (o *HardwareLifecycle) GetDocumentationOk() (*string, bool)`

GetDocumentationOk returns a tuple with the Documentation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDocumentation

`func (o *HardwareLifecycle) SetDocumentation(v string)`

SetDocumentation sets Documentation field to given value.

### HasDocumentation

`func (o *HardwareLifecycle) HasDocumentation() bool`

HasDocumentation returns a boolean if a field has been set.

### SetDocumentationNil

`func (o *HardwareLifecycle) SetDocumentationNil(b bool)`

 SetDocumentationNil sets the value for Documentation to be an explicit nil

### UnsetDocumentation
`func (o *HardwareLifecycle) UnsetDocumentation()`

UnsetDocumentation ensures that no value is present for Documentation, not even an explicit nil
### GetDescription

`func (o *HardwareLifecycle) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *HardwareLifecycle) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *HardwareLifecycle) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *HardwareLifecycle) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *HardwareLifecycle) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *HardwareLifecycle) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *HardwareLifecycle) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *HardwareLifecycle) HasComments() bool`

HasComments returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


