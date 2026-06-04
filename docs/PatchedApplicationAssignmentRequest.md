# PatchedApplicationAssignmentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Application** | Pointer to [**ApplicationAssignmentRequestApplication**](ApplicationAssignmentRequestApplication.md) |  | [optional] 
**AssignedObjectType** | Pointer to **string** |  | [optional] 
**AssignedObjectId** | Pointer to **int64** |  | [optional] 

## Methods

### NewPatchedApplicationAssignmentRequest

`func NewPatchedApplicationAssignmentRequest() *PatchedApplicationAssignmentRequest`

NewPatchedApplicationAssignmentRequest instantiates a new PatchedApplicationAssignmentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedApplicationAssignmentRequestWithDefaults

`func NewPatchedApplicationAssignmentRequestWithDefaults() *PatchedApplicationAssignmentRequest`

NewPatchedApplicationAssignmentRequestWithDefaults instantiates a new PatchedApplicationAssignmentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApplication

`func (o *PatchedApplicationAssignmentRequest) GetApplication() ApplicationAssignmentRequestApplication`

GetApplication returns the Application field if non-nil, zero value otherwise.

### GetApplicationOk

`func (o *PatchedApplicationAssignmentRequest) GetApplicationOk() (*ApplicationAssignmentRequestApplication, bool)`

GetApplicationOk returns a tuple with the Application field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplication

`func (o *PatchedApplicationAssignmentRequest) SetApplication(v ApplicationAssignmentRequestApplication)`

SetApplication sets Application field to given value.

### HasApplication

`func (o *PatchedApplicationAssignmentRequest) HasApplication() bool`

HasApplication returns a boolean if a field has been set.

### GetAssignedObjectType

`func (o *PatchedApplicationAssignmentRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *PatchedApplicationAssignmentRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *PatchedApplicationAssignmentRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.

### HasAssignedObjectType

`func (o *PatchedApplicationAssignmentRequest) HasAssignedObjectType() bool`

HasAssignedObjectType returns a boolean if a field has been set.

### GetAssignedObjectId

`func (o *PatchedApplicationAssignmentRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *PatchedApplicationAssignmentRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *PatchedApplicationAssignmentRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.

### HasAssignedObjectId

`func (o *PatchedApplicationAssignmentRequest) HasAssignedObjectId() bool`

HasAssignedObjectId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


