# PluginsNetboxSecuritySecurityZoneAssignmentsCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Zone** | [**PatchedSecurityZoneAssignmentRequestZone**](PatchedSecurityZoneAssignmentRequestZone.md) |  | 
**AssignedObjectType** | **string** |  | 
**AssignedObjectId** | Pointer to **NullableInt64** |  | [optional] 

## Methods

### NewPluginsNetboxSecuritySecurityZoneAssignmentsCreateRequest

`func NewPluginsNetboxSecuritySecurityZoneAssignmentsCreateRequest(zone PatchedSecurityZoneAssignmentRequestZone, assignedObjectType string, ) *PluginsNetboxSecuritySecurityZoneAssignmentsCreateRequest`

NewPluginsNetboxSecuritySecurityZoneAssignmentsCreateRequest instantiates a new PluginsNetboxSecuritySecurityZoneAssignmentsCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsNetboxSecuritySecurityZoneAssignmentsCreateRequestWithDefaults

`func NewPluginsNetboxSecuritySecurityZoneAssignmentsCreateRequestWithDefaults() *PluginsNetboxSecuritySecurityZoneAssignmentsCreateRequest`

NewPluginsNetboxSecuritySecurityZoneAssignmentsCreateRequestWithDefaults instantiates a new PluginsNetboxSecuritySecurityZoneAssignmentsCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetZone

`func (o *PluginsNetboxSecuritySecurityZoneAssignmentsCreateRequest) GetZone() PatchedSecurityZoneAssignmentRequestZone`

GetZone returns the Zone field if non-nil, zero value otherwise.

### GetZoneOk

`func (o *PluginsNetboxSecuritySecurityZoneAssignmentsCreateRequest) GetZoneOk() (*PatchedSecurityZoneAssignmentRequestZone, bool)`

GetZoneOk returns a tuple with the Zone field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetZone

`func (o *PluginsNetboxSecuritySecurityZoneAssignmentsCreateRequest) SetZone(v PatchedSecurityZoneAssignmentRequestZone)`

SetZone sets Zone field to given value.


### GetAssignedObjectType

`func (o *PluginsNetboxSecuritySecurityZoneAssignmentsCreateRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *PluginsNetboxSecuritySecurityZoneAssignmentsCreateRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *PluginsNetboxSecuritySecurityZoneAssignmentsCreateRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.


### GetAssignedObjectId

`func (o *PluginsNetboxSecuritySecurityZoneAssignmentsCreateRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *PluginsNetboxSecuritySecurityZoneAssignmentsCreateRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *PluginsNetboxSecuritySecurityZoneAssignmentsCreateRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.

### HasAssignedObjectId

`func (o *PluginsNetboxSecuritySecurityZoneAssignmentsCreateRequest) HasAssignedObjectId() bool`

HasAssignedObjectId returns a boolean if a field has been set.

### SetAssignedObjectIdNil

`func (o *PluginsNetboxSecuritySecurityZoneAssignmentsCreateRequest) SetAssignedObjectIdNil(b bool)`

 SetAssignedObjectIdNil sets the value for AssignedObjectId to be an explicit nil

### UnsetAssignedObjectId
`func (o *PluginsNetboxSecuritySecurityZoneAssignmentsCreateRequest) UnsetAssignedObjectId()`

UnsetAssignedObjectId ensures that no value is present for AssignedObjectId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


