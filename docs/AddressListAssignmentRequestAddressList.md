# AddressListAssignmentRequestAddressList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**AssignedObjectType** | **string** |  | 
**AssignedObjectId** | Pointer to **NullableInt64** |  | [optional] 

## Methods

### NewAddressListAssignmentRequestAddressList

`func NewAddressListAssignmentRequestAddressList(name string, assignedObjectType string, ) *AddressListAssignmentRequestAddressList`

NewAddressListAssignmentRequestAddressList instantiates a new AddressListAssignmentRequestAddressList object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAddressListAssignmentRequestAddressListWithDefaults

`func NewAddressListAssignmentRequestAddressListWithDefaults() *AddressListAssignmentRequestAddressList`

NewAddressListAssignmentRequestAddressListWithDefaults instantiates a new AddressListAssignmentRequestAddressList object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *AddressListAssignmentRequestAddressList) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *AddressListAssignmentRequestAddressList) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *AddressListAssignmentRequestAddressList) SetName(v string)`

SetName sets Name field to given value.


### GetAssignedObjectType

`func (o *AddressListAssignmentRequestAddressList) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *AddressListAssignmentRequestAddressList) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *AddressListAssignmentRequestAddressList) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.


### GetAssignedObjectId

`func (o *AddressListAssignmentRequestAddressList) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *AddressListAssignmentRequestAddressList) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *AddressListAssignmentRequestAddressList) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.

### HasAssignedObjectId

`func (o *AddressListAssignmentRequestAddressList) HasAssignedObjectId() bool`

HasAssignedObjectId returns a boolean if a field has been set.

### SetAssignedObjectIdNil

`func (o *AddressListAssignmentRequestAddressList) SetAssignedObjectIdNil(b bool)`

 SetAssignedObjectIdNil sets the value for AssignedObjectId to be an explicit nil

### UnsetAssignedObjectId
`func (o *AddressListAssignmentRequestAddressList) UnsetAssignedObjectId()`

UnsetAssignedObjectId ensures that no value is present for AssignedObjectId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


