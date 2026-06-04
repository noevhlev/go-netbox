# PatchedAddressSetAssignmentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AddressSet** | Pointer to [**AddressSetAssignmentRequestAddressSet**](AddressSetAssignmentRequestAddressSet.md) |  | [optional] 
**AssignedObjectType** | Pointer to **string** |  | [optional] 
**AssignedObjectId** | Pointer to **int64** |  | [optional] 

## Methods

### NewPatchedAddressSetAssignmentRequest

`func NewPatchedAddressSetAssignmentRequest() *PatchedAddressSetAssignmentRequest`

NewPatchedAddressSetAssignmentRequest instantiates a new PatchedAddressSetAssignmentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedAddressSetAssignmentRequestWithDefaults

`func NewPatchedAddressSetAssignmentRequestWithDefaults() *PatchedAddressSetAssignmentRequest`

NewPatchedAddressSetAssignmentRequestWithDefaults instantiates a new PatchedAddressSetAssignmentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAddressSet

`func (o *PatchedAddressSetAssignmentRequest) GetAddressSet() AddressSetAssignmentRequestAddressSet`

GetAddressSet returns the AddressSet field if non-nil, zero value otherwise.

### GetAddressSetOk

`func (o *PatchedAddressSetAssignmentRequest) GetAddressSetOk() (*AddressSetAssignmentRequestAddressSet, bool)`

GetAddressSetOk returns a tuple with the AddressSet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddressSet

`func (o *PatchedAddressSetAssignmentRequest) SetAddressSet(v AddressSetAssignmentRequestAddressSet)`

SetAddressSet sets AddressSet field to given value.

### HasAddressSet

`func (o *PatchedAddressSetAssignmentRequest) HasAddressSet() bool`

HasAddressSet returns a boolean if a field has been set.

### GetAssignedObjectType

`func (o *PatchedAddressSetAssignmentRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *PatchedAddressSetAssignmentRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *PatchedAddressSetAssignmentRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.

### HasAssignedObjectType

`func (o *PatchedAddressSetAssignmentRequest) HasAssignedObjectType() bool`

HasAssignedObjectType returns a boolean if a field has been set.

### GetAssignedObjectId

`func (o *PatchedAddressSetAssignmentRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *PatchedAddressSetAssignmentRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *PatchedAddressSetAssignmentRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.

### HasAssignedObjectId

`func (o *PatchedAddressSetAssignmentRequest) HasAssignedObjectId() bool`

HasAssignedObjectId returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


