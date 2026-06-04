# PluginsNetboxSecurityAddressListAssignmentsCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AddressList** | [**AddressListAssignmentRequestAddressList**](AddressListAssignmentRequestAddressList.md) |  | 
**AssignedObjectType** | **string** |  | 
**AssignedObjectId** | **int64** |  | 

## Methods

### NewPluginsNetboxSecurityAddressListAssignmentsCreateRequest

`func NewPluginsNetboxSecurityAddressListAssignmentsCreateRequest(addressList AddressListAssignmentRequestAddressList, assignedObjectType string, assignedObjectId int64, ) *PluginsNetboxSecurityAddressListAssignmentsCreateRequest`

NewPluginsNetboxSecurityAddressListAssignmentsCreateRequest instantiates a new PluginsNetboxSecurityAddressListAssignmentsCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsNetboxSecurityAddressListAssignmentsCreateRequestWithDefaults

`func NewPluginsNetboxSecurityAddressListAssignmentsCreateRequestWithDefaults() *PluginsNetboxSecurityAddressListAssignmentsCreateRequest`

NewPluginsNetboxSecurityAddressListAssignmentsCreateRequestWithDefaults instantiates a new PluginsNetboxSecurityAddressListAssignmentsCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAddressList

`func (o *PluginsNetboxSecurityAddressListAssignmentsCreateRequest) GetAddressList() AddressListAssignmentRequestAddressList`

GetAddressList returns the AddressList field if non-nil, zero value otherwise.

### GetAddressListOk

`func (o *PluginsNetboxSecurityAddressListAssignmentsCreateRequest) GetAddressListOk() (*AddressListAssignmentRequestAddressList, bool)`

GetAddressListOk returns a tuple with the AddressList field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddressList

`func (o *PluginsNetboxSecurityAddressListAssignmentsCreateRequest) SetAddressList(v AddressListAssignmentRequestAddressList)`

SetAddressList sets AddressList field to given value.


### GetAssignedObjectType

`func (o *PluginsNetboxSecurityAddressListAssignmentsCreateRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *PluginsNetboxSecurityAddressListAssignmentsCreateRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *PluginsNetboxSecurityAddressListAssignmentsCreateRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.


### GetAssignedObjectId

`func (o *PluginsNetboxSecurityAddressListAssignmentsCreateRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *PluginsNetboxSecurityAddressListAssignmentsCreateRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *PluginsNetboxSecurityAddressListAssignmentsCreateRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


