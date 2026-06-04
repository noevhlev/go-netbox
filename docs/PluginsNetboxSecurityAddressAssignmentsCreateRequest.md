# PluginsNetboxSecurityAddressAssignmentsCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Address** | [**AddressAssignmentRequestAddress**](AddressAssignmentRequestAddress.md) |  | 
**AssignedObjectType** | **string** |  | 
**AssignedObjectId** | **int64** |  | 

## Methods

### NewPluginsNetboxSecurityAddressAssignmentsCreateRequest

`func NewPluginsNetboxSecurityAddressAssignmentsCreateRequest(address AddressAssignmentRequestAddress, assignedObjectType string, assignedObjectId int64, ) *PluginsNetboxSecurityAddressAssignmentsCreateRequest`

NewPluginsNetboxSecurityAddressAssignmentsCreateRequest instantiates a new PluginsNetboxSecurityAddressAssignmentsCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsNetboxSecurityAddressAssignmentsCreateRequestWithDefaults

`func NewPluginsNetboxSecurityAddressAssignmentsCreateRequestWithDefaults() *PluginsNetboxSecurityAddressAssignmentsCreateRequest`

NewPluginsNetboxSecurityAddressAssignmentsCreateRequestWithDefaults instantiates a new PluginsNetboxSecurityAddressAssignmentsCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAddress

`func (o *PluginsNetboxSecurityAddressAssignmentsCreateRequest) GetAddress() AddressAssignmentRequestAddress`

GetAddress returns the Address field if non-nil, zero value otherwise.

### GetAddressOk

`func (o *PluginsNetboxSecurityAddressAssignmentsCreateRequest) GetAddressOk() (*AddressAssignmentRequestAddress, bool)`

GetAddressOk returns a tuple with the Address field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddress

`func (o *PluginsNetboxSecurityAddressAssignmentsCreateRequest) SetAddress(v AddressAssignmentRequestAddress)`

SetAddress sets Address field to given value.


### GetAssignedObjectType

`func (o *PluginsNetboxSecurityAddressAssignmentsCreateRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *PluginsNetboxSecurityAddressAssignmentsCreateRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *PluginsNetboxSecurityAddressAssignmentsCreateRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.


### GetAssignedObjectId

`func (o *PluginsNetboxSecurityAddressAssignmentsCreateRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *PluginsNetboxSecurityAddressAssignmentsCreateRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *PluginsNetboxSecurityAddressAssignmentsCreateRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


