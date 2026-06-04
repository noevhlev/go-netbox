# PluginsNetboxSecurityApplicationSetAssignmentsCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApplicationSet** | [**ApplicationSetAssignmentRequestApplicationSet**](ApplicationSetAssignmentRequestApplicationSet.md) |  | 
**AssignedObjectType** | **string** |  | 
**AssignedObjectId** | **int64** |  | 

## Methods

### NewPluginsNetboxSecurityApplicationSetAssignmentsCreateRequest

`func NewPluginsNetboxSecurityApplicationSetAssignmentsCreateRequest(applicationSet ApplicationSetAssignmentRequestApplicationSet, assignedObjectType string, assignedObjectId int64, ) *PluginsNetboxSecurityApplicationSetAssignmentsCreateRequest`

NewPluginsNetboxSecurityApplicationSetAssignmentsCreateRequest instantiates a new PluginsNetboxSecurityApplicationSetAssignmentsCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsNetboxSecurityApplicationSetAssignmentsCreateRequestWithDefaults

`func NewPluginsNetboxSecurityApplicationSetAssignmentsCreateRequestWithDefaults() *PluginsNetboxSecurityApplicationSetAssignmentsCreateRequest`

NewPluginsNetboxSecurityApplicationSetAssignmentsCreateRequestWithDefaults instantiates a new PluginsNetboxSecurityApplicationSetAssignmentsCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApplicationSet

`func (o *PluginsNetboxSecurityApplicationSetAssignmentsCreateRequest) GetApplicationSet() ApplicationSetAssignmentRequestApplicationSet`

GetApplicationSet returns the ApplicationSet field if non-nil, zero value otherwise.

### GetApplicationSetOk

`func (o *PluginsNetboxSecurityApplicationSetAssignmentsCreateRequest) GetApplicationSetOk() (*ApplicationSetAssignmentRequestApplicationSet, bool)`

GetApplicationSetOk returns a tuple with the ApplicationSet field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationSet

`func (o *PluginsNetboxSecurityApplicationSetAssignmentsCreateRequest) SetApplicationSet(v ApplicationSetAssignmentRequestApplicationSet)`

SetApplicationSet sets ApplicationSet field to given value.


### GetAssignedObjectType

`func (o *PluginsNetboxSecurityApplicationSetAssignmentsCreateRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *PluginsNetboxSecurityApplicationSetAssignmentsCreateRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *PluginsNetboxSecurityApplicationSetAssignmentsCreateRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.


### GetAssignedObjectId

`func (o *PluginsNetboxSecurityApplicationSetAssignmentsCreateRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *PluginsNetboxSecurityApplicationSetAssignmentsCreateRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *PluginsNetboxSecurityApplicationSetAssignmentsCreateRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


