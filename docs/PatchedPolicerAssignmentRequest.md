# PatchedPolicerAssignmentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Policer** | Pointer to [**PatchedPolicerAssignmentRequestPolicer**](PatchedPolicerAssignmentRequestPolicer.md) |  | [optional] 
**AssignedObjectType** | Pointer to **string** |  | [optional] 
**AssignedObjectId** | Pointer to **int64** |  | [optional] 

## Methods

### NewPatchedPolicerAssignmentRequest

`func NewPatchedPolicerAssignmentRequest() *PatchedPolicerAssignmentRequest`

NewPatchedPolicerAssignmentRequest instantiates a new PatchedPolicerAssignmentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedPolicerAssignmentRequestWithDefaults

`func NewPatchedPolicerAssignmentRequestWithDefaults() *PatchedPolicerAssignmentRequest`

NewPatchedPolicerAssignmentRequestWithDefaults instantiates a new PatchedPolicerAssignmentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPolicer

`func (o *PatchedPolicerAssignmentRequest) GetPolicer() PatchedPolicerAssignmentRequestPolicer`

GetPolicer returns the Policer field if non-nil, zero value otherwise.

### GetPolicerOk

`func (o *PatchedPolicerAssignmentRequest) GetPolicerOk() (*PatchedPolicerAssignmentRequestPolicer, bool)`

GetPolicerOk returns a tuple with the Policer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPolicer

`func (o *PatchedPolicerAssignmentRequest) SetPolicer(v PatchedPolicerAssignmentRequestPolicer)`

SetPolicer sets Policer field to given value.

### HasPolicer

`func (o *PatchedPolicerAssignmentRequest) HasPolicer() bool`

HasPolicer returns a boolean if a field has been set.

### GetAssignedObjectType

`func (o *PatchedPolicerAssignmentRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *PatchedPolicerAssignmentRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *PatchedPolicerAssignmentRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.

### HasAssignedObjectType

`func (o *PatchedPolicerAssignmentRequest) HasAssignedObjectType() bool`

HasAssignedObjectType returns a boolean if a field has been set.

### GetAssignedObjectId

`func (o *PatchedPolicerAssignmentRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *PatchedPolicerAssignmentRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *PatchedPolicerAssignmentRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.

### HasAssignedObjectId

`func (o *PatchedPolicerAssignmentRequest) HasAssignedObjectId() bool`

HasAssignedObjectId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


