# PluginsNetboxSecurityAddressSetAssignmentsCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AddressSet** | [**AddressSetAssignmentRequestAddressSet**](AddressSetAssignmentRequestAddressSet.md) |  | 
**AssignedObjectType** | **string** |  | 
**AssignedObjectId** | **int64** |  | 

## Methods

### NewPluginsNetboxSecurityAddressSetAssignmentsCreateRequest

`func NewPluginsNetboxSecurityAddressSetAssignmentsCreateRequest(addressSet AddressSetAssignmentRequestAddressSet, assignedObjectType string, assignedObjectId int64, ) *PluginsNetboxSecurityAddressSetAssignmentsCreateRequest`

NewPluginsNetboxSecurityAddressSetAssignmentsCreateRequest instantiates a new PluginsNetboxSecurityAddressSetAssignmentsCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsNetboxSecurityAddressSetAssignmentsCreateRequestWithDefaults

`func NewPluginsNetboxSecurityAddressSetAssignmentsCreateRequestWithDefaults() *PluginsNetboxSecurityAddressSetAssignmentsCreateRequest`

NewPluginsNetboxSecurityAddressSetAssignmentsCreateRequestWithDefaults instantiates a new PluginsNetboxSecurityAddressSetAssignmentsCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAddressSet

`func (o *PluginsNetboxSecurityAddressSetAssignmentsCreateRequest) GetAddressSet() AddressSetAssignmentRequestAddressSet`

GetAddressSet returns the AddressSet field if non-nil, zero value otherwise.

### GetAddressSetOk

`func (o *PluginsNetboxSecurityAddressSetAssignmentsCreateRequest) GetAddressSetOk() (*AddressSetAssignmentRequestAddressSet, bool)`

GetAddressSetOk returns a tuple with the AddressSet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddressSet

`func (o *PluginsNetboxSecurityAddressSetAssignmentsCreateRequest) SetAddressSet(v AddressSetAssignmentRequestAddressSet)`

SetAddressSet sets AddressSet field to given value.


### GetAssignedObjectType

`func (o *PluginsNetboxSecurityAddressSetAssignmentsCreateRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *PluginsNetboxSecurityAddressSetAssignmentsCreateRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *PluginsNetboxSecurityAddressSetAssignmentsCreateRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.


### GetAssignedObjectId

`func (o *PluginsNetboxSecurityAddressSetAssignmentsCreateRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *PluginsNetboxSecurityAddressSetAssignmentsCreateRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *PluginsNetboxSecurityAddressSetAssignmentsCreateRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


