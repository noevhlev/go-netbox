# FirewallFilterAssignmentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FirewallFilter** | [**FirewallFilterAssignmentRequestFirewallFilter**](FirewallFilterAssignmentRequestFirewallFilter.md) |  | 
**AssignedObjectType** | **string** |  | 
**AssignedObjectId** | **int64** |  | 

## Methods

### NewFirewallFilterAssignmentRequest

`func NewFirewallFilterAssignmentRequest(firewallFilter FirewallFilterAssignmentRequestFirewallFilter, assignedObjectType string, assignedObjectId int64, ) *FirewallFilterAssignmentRequest`

NewFirewallFilterAssignmentRequest instantiates a new FirewallFilterAssignmentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFirewallFilterAssignmentRequestWithDefaults

`func NewFirewallFilterAssignmentRequestWithDefaults() *FirewallFilterAssignmentRequest`

NewFirewallFilterAssignmentRequestWithDefaults instantiates a new FirewallFilterAssignmentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFirewallFilter

`func (o *FirewallFilterAssignmentRequest) GetFirewallFilter() FirewallFilterAssignmentRequestFirewallFilter`

GetFirewallFilter returns the FirewallFilter field if non-nil, zero value otherwise.

### GetFirewallFilterOk

`func (o *FirewallFilterAssignmentRequest) GetFirewallFilterOk() (*FirewallFilterAssignmentRequestFirewallFilter, bool)`

GetFirewallFilterOk returns a tuple with the FirewallFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirewallFilter

`func (o *FirewallFilterAssignmentRequest) SetFirewallFilter(v FirewallFilterAssignmentRequestFirewallFilter)`

SetFirewallFilter sets FirewallFilter field to given value.


### GetAssignedObjectType

`func (o *FirewallFilterAssignmentRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *FirewallFilterAssignmentRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *FirewallFilterAssignmentRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.


### GetAssignedObjectId

`func (o *FirewallFilterAssignmentRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *FirewallFilterAssignmentRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *FirewallFilterAssignmentRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


