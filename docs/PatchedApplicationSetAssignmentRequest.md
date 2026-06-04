# PatchedApplicationSetAssignmentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApplicationSet** | Pointer to [**ApplicationSetAssignmentRequestApplicationSet**](ApplicationSetAssignmentRequestApplicationSet.md) |  | [optional] 
**AssignedObjectType** | Pointer to **string** |  | [optional] 
**AssignedObjectId** | Pointer to **int64** |  | [optional] 

## Methods

### NewPatchedApplicationSetAssignmentRequest

`func NewPatchedApplicationSetAssignmentRequest() *PatchedApplicationSetAssignmentRequest`

NewPatchedApplicationSetAssignmentRequest instantiates a new PatchedApplicationSetAssignmentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedApplicationSetAssignmentRequestWithDefaults

`func NewPatchedApplicationSetAssignmentRequestWithDefaults() *PatchedApplicationSetAssignmentRequest`

NewPatchedApplicationSetAssignmentRequestWithDefaults instantiates a new PatchedApplicationSetAssignmentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApplicationSet

`func (o *PatchedApplicationSetAssignmentRequest) GetApplicationSet() ApplicationSetAssignmentRequestApplicationSet`

GetApplicationSet returns the ApplicationSet field if non-nil, zero value otherwise.

### GetApplicationSetOk

`func (o *PatchedApplicationSetAssignmentRequest) GetApplicationSetOk() (*ApplicationSetAssignmentRequestApplicationSet, bool)`

GetApplicationSetOk returns a tuple with the ApplicationSet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationSet

`func (o *PatchedApplicationSetAssignmentRequest) SetApplicationSet(v ApplicationSetAssignmentRequestApplicationSet)`

SetApplicationSet sets ApplicationSet field to given value.

### HasApplicationSet

`func (o *PatchedApplicationSetAssignmentRequest) HasApplicationSet() bool`

HasApplicationSet returns a boolean if a field has been set.

### GetAssignedObjectType

`func (o *PatchedApplicationSetAssignmentRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *PatchedApplicationSetAssignmentRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *PatchedApplicationSetAssignmentRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.

### HasAssignedObjectType

`func (o *PatchedApplicationSetAssignmentRequest) HasAssignedObjectType() bool`

HasAssignedObjectType returns a boolean if a field has been set.

### GetAssignedObjectId

`func (o *PatchedApplicationSetAssignmentRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *PatchedApplicationSetAssignmentRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *PatchedApplicationSetAssignmentRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.

### HasAssignedObjectId

`func (o *PatchedApplicationSetAssignmentRequest) HasAssignedObjectId() bool`

HasAssignedObjectId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


