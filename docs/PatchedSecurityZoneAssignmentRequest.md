# PatchedSecurityZoneAssignmentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Zone** | Pointer to [**PatchedSecurityZoneAssignmentRequestZone**](PatchedSecurityZoneAssignmentRequestZone.md) |  | [optional] 
**AssignedObjectType** | Pointer to **string** |  | [optional] 
**AssignedObjectId** | Pointer to **NullableInt64** |  | [optional] 

## Methods

### NewPatchedSecurityZoneAssignmentRequest

`func NewPatchedSecurityZoneAssignmentRequest() *PatchedSecurityZoneAssignmentRequest`

NewPatchedSecurityZoneAssignmentRequest instantiates a new PatchedSecurityZoneAssignmentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedSecurityZoneAssignmentRequestWithDefaults

`func NewPatchedSecurityZoneAssignmentRequestWithDefaults() *PatchedSecurityZoneAssignmentRequest`

NewPatchedSecurityZoneAssignmentRequestWithDefaults instantiates a new PatchedSecurityZoneAssignmentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetZone

`func (o *PatchedSecurityZoneAssignmentRequest) GetZone() PatchedSecurityZoneAssignmentRequestZone`

GetZone returns the Zone field if non-nil, zero value otherwise.

### GetZoneOk

`func (o *PatchedSecurityZoneAssignmentRequest) GetZoneOk() (*PatchedSecurityZoneAssignmentRequestZone, bool)`

GetZoneOk returns a tuple with the Zone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetZone

`func (o *PatchedSecurityZoneAssignmentRequest) SetZone(v PatchedSecurityZoneAssignmentRequestZone)`

SetZone sets Zone field to given value.

### HasZone

`func (o *PatchedSecurityZoneAssignmentRequest) HasZone() bool`

HasZone returns a boolean if a field has been set.

### GetAssignedObjectType

`func (o *PatchedSecurityZoneAssignmentRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *PatchedSecurityZoneAssignmentRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *PatchedSecurityZoneAssignmentRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.

### HasAssignedObjectType

`func (o *PatchedSecurityZoneAssignmentRequest) HasAssignedObjectType() bool`

HasAssignedObjectType returns a boolean if a field has been set.

### GetAssignedObjectId

`func (o *PatchedSecurityZoneAssignmentRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *PatchedSecurityZoneAssignmentRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *PatchedSecurityZoneAssignmentRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.

### HasAssignedObjectId

`func (o *PatchedSecurityZoneAssignmentRequest) HasAssignedObjectId() bool`

HasAssignedObjectId returns a boolean if a field has been set.

### SetAssignedObjectIdNil

`func (o *PatchedSecurityZoneAssignmentRequest) SetAssignedObjectIdNil(b bool)`

 SetAssignedObjectIdNil sets the value for AssignedObjectId to be an explicit nil

### UnsetAssignedObjectId
`func (o *PatchedSecurityZoneAssignmentRequest) UnsetAssignedObjectId()`

UnsetAssignedObjectId ensures that no value is present for AssignedObjectId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


