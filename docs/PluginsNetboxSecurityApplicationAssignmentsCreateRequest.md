# PluginsNetboxSecurityApplicationAssignmentsCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Application** | [**ApplicationAssignmentRequestApplication**](ApplicationAssignmentRequestApplication.md) |  | 
**AssignedObjectType** | **string** |  | 
**AssignedObjectId** | **int64** |  | 

## Methods

### NewPluginsNetboxSecurityApplicationAssignmentsCreateRequest

`func NewPluginsNetboxSecurityApplicationAssignmentsCreateRequest(application ApplicationAssignmentRequestApplication, assignedObjectType string, assignedObjectId int64, ) *PluginsNetboxSecurityApplicationAssignmentsCreateRequest`

NewPluginsNetboxSecurityApplicationAssignmentsCreateRequest instantiates a new PluginsNetboxSecurityApplicationAssignmentsCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsNetboxSecurityApplicationAssignmentsCreateRequestWithDefaults

`func NewPluginsNetboxSecurityApplicationAssignmentsCreateRequestWithDefaults() *PluginsNetboxSecurityApplicationAssignmentsCreateRequest`

NewPluginsNetboxSecurityApplicationAssignmentsCreateRequestWithDefaults instantiates a new PluginsNetboxSecurityApplicationAssignmentsCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApplication

`func (o *PluginsNetboxSecurityApplicationAssignmentsCreateRequest) GetApplication() ApplicationAssignmentRequestApplication`

GetApplication returns the Application field if non-nil, zero value otherwise.

### GetApplicationOk

`func (o *PluginsNetboxSecurityApplicationAssignmentsCreateRequest) GetApplicationOk() (*ApplicationAssignmentRequestApplication, bool)`

GetApplicationOk returns a tuple with the Application field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplication

`func (o *PluginsNetboxSecurityApplicationAssignmentsCreateRequest) SetApplication(v ApplicationAssignmentRequestApplication)`

SetApplication sets Application field to given value.


### GetAssignedObjectType

`func (o *PluginsNetboxSecurityApplicationAssignmentsCreateRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *PluginsNetboxSecurityApplicationAssignmentsCreateRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *PluginsNetboxSecurityApplicationAssignmentsCreateRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.


### GetAssignedObjectId

`func (o *PluginsNetboxSecurityApplicationAssignmentsCreateRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *PluginsNetboxSecurityApplicationAssignmentsCreateRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *PluginsNetboxSecurityApplicationAssignmentsCreateRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


