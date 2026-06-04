# PluginsNetboxSecurityPolicerAssignmentsCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Policer** | [**PatchedPolicerAssignmentRequestPolicer**](PatchedPolicerAssignmentRequestPolicer.md) |  | 
**AssignedObjectType** | **string** |  | 
**AssignedObjectId** | **int64** |  | 

## Methods

### NewPluginsNetboxSecurityPolicerAssignmentsCreateRequest

`func NewPluginsNetboxSecurityPolicerAssignmentsCreateRequest(policer PatchedPolicerAssignmentRequestPolicer, assignedObjectType string, assignedObjectId int64, ) *PluginsNetboxSecurityPolicerAssignmentsCreateRequest`

NewPluginsNetboxSecurityPolicerAssignmentsCreateRequest instantiates a new PluginsNetboxSecurityPolicerAssignmentsCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsNetboxSecurityPolicerAssignmentsCreateRequestWithDefaults

`func NewPluginsNetboxSecurityPolicerAssignmentsCreateRequestWithDefaults() *PluginsNetboxSecurityPolicerAssignmentsCreateRequest`

NewPluginsNetboxSecurityPolicerAssignmentsCreateRequestWithDefaults instantiates a new PluginsNetboxSecurityPolicerAssignmentsCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPolicer

`func (o *PluginsNetboxSecurityPolicerAssignmentsCreateRequest) GetPolicer() PatchedPolicerAssignmentRequestPolicer`

GetPolicer returns the Policer field if non-nil, zero value otherwise.

### GetPolicerOk

`func (o *PluginsNetboxSecurityPolicerAssignmentsCreateRequest) GetPolicerOk() (*PatchedPolicerAssignmentRequestPolicer, bool)`

GetPolicerOk returns a tuple with the Policer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicer

`func (o *PluginsNetboxSecurityPolicerAssignmentsCreateRequest) SetPolicer(v PatchedPolicerAssignmentRequestPolicer)`

SetPolicer sets Policer field to given value.


### GetAssignedObjectType

`func (o *PluginsNetboxSecurityPolicerAssignmentsCreateRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *PluginsNetboxSecurityPolicerAssignmentsCreateRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *PluginsNetboxSecurityPolicerAssignmentsCreateRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.


### GetAssignedObjectId

`func (o *PluginsNetboxSecurityPolicerAssignmentsCreateRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *PluginsNetboxSecurityPolicerAssignmentsCreateRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *PluginsNetboxSecurityPolicerAssignmentsCreateRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


