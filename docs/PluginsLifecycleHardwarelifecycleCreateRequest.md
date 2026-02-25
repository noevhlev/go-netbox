# PluginsLifecycleHardwarelifecycleCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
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

### NewPluginsLifecycleHardwarelifecycleCreateRequest

`func NewPluginsLifecycleHardwarelifecycleCreateRequest(assignedObjectType string, endOfSale string, endOfSupport string, ) *PluginsLifecycleHardwarelifecycleCreateRequest`

NewPluginsLifecycleHardwarelifecycleCreateRequest instantiates a new PluginsLifecycleHardwarelifecycleCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsLifecycleHardwarelifecycleCreateRequestWithDefaults

`func NewPluginsLifecycleHardwarelifecycleCreateRequestWithDefaults() *PluginsLifecycleHardwarelifecycleCreateRequest`

NewPluginsLifecycleHardwarelifecycleCreateRequestWithDefaults instantiates a new PluginsLifecycleHardwarelifecycleCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAssignedObjectType

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.


### GetAssignedObjectId

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.

### HasAssignedObjectId

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) HasAssignedObjectId() bool`

HasAssignedObjectId returns a boolean if a field has been set.

### SetAssignedObjectIdNil

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) SetAssignedObjectIdNil(b bool)`

 SetAssignedObjectIdNil sets the value for AssignedObjectId to be an explicit nil

### UnsetAssignedObjectId
`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) UnsetAssignedObjectId()`

UnsetAssignedObjectId ensures that no value is present for AssignedObjectId, not even an explicit nil
### GetEndOfSale

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) GetEndOfSale() string`

GetEndOfSale returns the EndOfSale field if non-nil, zero value otherwise.

### GetEndOfSaleOk

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) GetEndOfSaleOk() (*string, bool)`

GetEndOfSaleOk returns a tuple with the EndOfSale field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndOfSale

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) SetEndOfSale(v string)`

SetEndOfSale sets EndOfSale field to given value.


### GetEndOfMaintenance

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) GetEndOfMaintenance() string`

GetEndOfMaintenance returns the EndOfMaintenance field if non-nil, zero value otherwise.

### GetEndOfMaintenanceOk

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) GetEndOfMaintenanceOk() (*string, bool)`

GetEndOfMaintenanceOk returns a tuple with the EndOfMaintenance field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndOfMaintenance

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) SetEndOfMaintenance(v string)`

SetEndOfMaintenance sets EndOfMaintenance field to given value.

### HasEndOfMaintenance

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) HasEndOfMaintenance() bool`

HasEndOfMaintenance returns a boolean if a field has been set.

### GetEndOfSecurity

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) GetEndOfSecurity() string`

GetEndOfSecurity returns the EndOfSecurity field if non-nil, zero value otherwise.

### GetEndOfSecurityOk

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) GetEndOfSecurityOk() (*string, bool)`

GetEndOfSecurityOk returns a tuple with the EndOfSecurity field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndOfSecurity

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) SetEndOfSecurity(v string)`

SetEndOfSecurity sets EndOfSecurity field to given value.

### HasEndOfSecurity

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) HasEndOfSecurity() bool`

HasEndOfSecurity returns a boolean if a field has been set.

### GetLastContractAttach

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) GetLastContractAttach() string`

GetLastContractAttach returns the LastContractAttach field if non-nil, zero value otherwise.

### GetLastContractAttachOk

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) GetLastContractAttachOk() (*string, bool)`

GetLastContractAttachOk returns a tuple with the LastContractAttach field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastContractAttach

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) SetLastContractAttach(v string)`

SetLastContractAttach sets LastContractAttach field to given value.

### HasLastContractAttach

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) HasLastContractAttach() bool`

HasLastContractAttach returns a boolean if a field has been set.

### GetLastContractRenewal

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) GetLastContractRenewal() string`

GetLastContractRenewal returns the LastContractRenewal field if non-nil, zero value otherwise.

### GetLastContractRenewalOk

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) GetLastContractRenewalOk() (*string, bool)`

GetLastContractRenewalOk returns a tuple with the LastContractRenewal field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastContractRenewal

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) SetLastContractRenewal(v string)`

SetLastContractRenewal sets LastContractRenewal field to given value.

### HasLastContractRenewal

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) HasLastContractRenewal() bool`

HasLastContractRenewal returns a boolean if a field has been set.

### GetEndOfSupport

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) GetEndOfSupport() string`

GetEndOfSupport returns the EndOfSupport field if non-nil, zero value otherwise.

### GetEndOfSupportOk

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) GetEndOfSupportOk() (*string, bool)`

GetEndOfSupportOk returns a tuple with the EndOfSupport field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetEndOfSupport

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) SetEndOfSupport(v string)`

SetEndOfSupport sets EndOfSupport field to given value.


### GetNotice

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) GetNotice() string`

GetNotice returns the Notice field if non-nil, zero value otherwise.

### GetNoticeOk

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) GetNoticeOk() (*string, bool)`

GetNoticeOk returns a tuple with the Notice field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNotice

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) SetNotice(v string)`

SetNotice sets Notice field to given value.

### HasNotice

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) HasNotice() bool`

HasNotice returns a boolean if a field has been set.

### SetNoticeNil

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) SetNoticeNil(b bool)`

 SetNoticeNil sets the value for Notice to be an explicit nil

### UnsetNotice
`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) UnsetNotice()`

UnsetNotice ensures that no value is present for Notice, not even an explicit nil
### GetDocumentation

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) GetDocumentation() string`

GetDocumentation returns the Documentation field if non-nil, zero value otherwise.

### GetDocumentationOk

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) GetDocumentationOk() (*string, bool)`

GetDocumentationOk returns a tuple with the Documentation field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDocumentation

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) SetDocumentation(v string)`

SetDocumentation sets Documentation field to given value.

### HasDocumentation

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) HasDocumentation() bool`

HasDocumentation returns a boolean if a field has been set.

### SetDocumentationNil

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) SetDocumentationNil(b bool)`

 SetDocumentationNil sets the value for Documentation to be an explicit nil

### UnsetDocumentation
`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) UnsetDocumentation()`

UnsetDocumentation ensures that no value is present for Documentation, not even an explicit nil
### GetDescription

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PluginsLifecycleHardwarelifecycleCreateRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


