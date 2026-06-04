# SecurityZoneAssignmentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Zone** | [**PatchedSecurityZoneAssignmentRequestZone**](PatchedSecurityZoneAssignmentRequestZone.md) |  | 
**AssignedObjectType** | **string** |  | 
**AssignedObjectId** | Pointer to **NullableInt64** |  | [optional] 

## Methods

### NewSecurityZoneAssignmentRequest

`func NewSecurityZoneAssignmentRequest(zone PatchedSecurityZoneAssignmentRequestZone, assignedObjectType string, ) *SecurityZoneAssignmentRequest`

NewSecurityZoneAssignmentRequest instantiates a new SecurityZoneAssignmentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSecurityZoneAssignmentRequestWithDefaults

`func NewSecurityZoneAssignmentRequestWithDefaults() *SecurityZoneAssignmentRequest`

NewSecurityZoneAssignmentRequestWithDefaults instantiates a new SecurityZoneAssignmentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetZone

`func (o *SecurityZoneAssignmentRequest) GetZone() PatchedSecurityZoneAssignmentRequestZone`

GetZone returns the Zone field if non-nil, zero value otherwise.

### GetZoneOk

`func (o *SecurityZoneAssignmentRequest) GetZoneOk() (*PatchedSecurityZoneAssignmentRequestZone, bool)`

GetZoneOk returns a tuple with the Zone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetZone

`func (o *SecurityZoneAssignmentRequest) SetZone(v PatchedSecurityZoneAssignmentRequestZone)`

SetZone sets Zone field to given value.


### GetAssignedObjectType

`func (o *SecurityZoneAssignmentRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *SecurityZoneAssignmentRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *SecurityZoneAssignmentRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.


### GetAssignedObjectId

`func (o *SecurityZoneAssignmentRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *SecurityZoneAssignmentRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *SecurityZoneAssignmentRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.

### HasAssignedObjectId

`func (o *SecurityZoneAssignmentRequest) HasAssignedObjectId() bool`

HasAssignedObjectId returns a boolean if a field has been set.

### SetAssignedObjectIdNil

`func (o *SecurityZoneAssignmentRequest) SetAssignedObjectIdNil(b bool)`

 SetAssignedObjectIdNil sets the value for AssignedObjectId to be an explicit nil

### UnsetAssignedObjectId
`func (o *SecurityZoneAssignmentRequest) UnsetAssignedObjectId()`

UnsetAssignedObjectId ensures that no value is present for AssignedObjectId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


