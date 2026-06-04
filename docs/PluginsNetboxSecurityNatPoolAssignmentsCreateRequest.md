# PluginsNetboxSecurityNatPoolAssignmentsCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Pool** | [**NatPoolAssignmentRequestPool**](NatPoolAssignmentRequestPool.md) |  | 
**AssignedObjectType** | **string** |  | 
**AssignedObjectId** | **int64** |  | 

## Methods

### NewPluginsNetboxSecurityNatPoolAssignmentsCreateRequest

`func NewPluginsNetboxSecurityNatPoolAssignmentsCreateRequest(pool NatPoolAssignmentRequestPool, assignedObjectType string, assignedObjectId int64, ) *PluginsNetboxSecurityNatPoolAssignmentsCreateRequest`

NewPluginsNetboxSecurityNatPoolAssignmentsCreateRequest instantiates a new PluginsNetboxSecurityNatPoolAssignmentsCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsNetboxSecurityNatPoolAssignmentsCreateRequestWithDefaults

`func NewPluginsNetboxSecurityNatPoolAssignmentsCreateRequestWithDefaults() *PluginsNetboxSecurityNatPoolAssignmentsCreateRequest`

NewPluginsNetboxSecurityNatPoolAssignmentsCreateRequestWithDefaults instantiates a new PluginsNetboxSecurityNatPoolAssignmentsCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPool

`func (o *PluginsNetboxSecurityNatPoolAssignmentsCreateRequest) GetPool() NatPoolAssignmentRequestPool`

GetPool returns the Pool field if non-nil, zero value otherwise.

### GetPoolOk

`func (o *PluginsNetboxSecurityNatPoolAssignmentsCreateRequest) GetPoolOk() (*NatPoolAssignmentRequestPool, bool)`

GetPoolOk returns a tuple with the Pool field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPool

`func (o *PluginsNetboxSecurityNatPoolAssignmentsCreateRequest) SetPool(v NatPoolAssignmentRequestPool)`

SetPool sets Pool field to given value.


### GetAssignedObjectType

`func (o *PluginsNetboxSecurityNatPoolAssignmentsCreateRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *PluginsNetboxSecurityNatPoolAssignmentsCreateRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *PluginsNetboxSecurityNatPoolAssignmentsCreateRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.


### GetAssignedObjectId

`func (o *PluginsNetboxSecurityNatPoolAssignmentsCreateRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *PluginsNetboxSecurityNatPoolAssignmentsCreateRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *PluginsNetboxSecurityNatPoolAssignmentsCreateRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


