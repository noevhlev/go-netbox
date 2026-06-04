# ApplicationSetAssignmentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApplicationSet** | [**ApplicationSetAssignmentRequestApplicationSet**](ApplicationSetAssignmentRequestApplicationSet.md) |  | 
**AssignedObjectType** | **string** |  | 
**AssignedObjectId** | **int64** |  | 

## Methods

### NewApplicationSetAssignmentRequest

`func NewApplicationSetAssignmentRequest(applicationSet ApplicationSetAssignmentRequestApplicationSet, assignedObjectType string, assignedObjectId int64, ) *ApplicationSetAssignmentRequest`

NewApplicationSetAssignmentRequest instantiates a new ApplicationSetAssignmentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewApplicationSetAssignmentRequestWithDefaults

`func NewApplicationSetAssignmentRequestWithDefaults() *ApplicationSetAssignmentRequest`

NewApplicationSetAssignmentRequestWithDefaults instantiates a new ApplicationSetAssignmentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApplicationSet

`func (o *ApplicationSetAssignmentRequest) GetApplicationSet() ApplicationSetAssignmentRequestApplicationSet`

GetApplicationSet returns the ApplicationSet field if non-nil, zero value otherwise.

### GetApplicationSetOk

`func (o *ApplicationSetAssignmentRequest) GetApplicationSetOk() (*ApplicationSetAssignmentRequestApplicationSet, bool)`

GetApplicationSetOk returns a tuple with the ApplicationSet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationSet

`func (o *ApplicationSetAssignmentRequest) SetApplicationSet(v ApplicationSetAssignmentRequestApplicationSet)`

SetApplicationSet sets ApplicationSet field to given value.


### GetAssignedObjectType

`func (o *ApplicationSetAssignmentRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *ApplicationSetAssignmentRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *ApplicationSetAssignmentRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.


### GetAssignedObjectId

`func (o *ApplicationSetAssignmentRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *ApplicationSetAssignmentRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *ApplicationSetAssignmentRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


