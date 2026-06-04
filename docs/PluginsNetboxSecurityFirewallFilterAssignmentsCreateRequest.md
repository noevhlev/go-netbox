# PluginsNetboxSecurityFirewallFilterAssignmentsCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**FirewallFilter** | [**FirewallFilterAssignmentRequestFirewallFilter**](FirewallFilterAssignmentRequestFirewallFilter.md) |  | 
**AssignedObjectType** | **string** |  | 
**AssignedObjectId** | **int64** |  | 

## Methods

### NewPluginsNetboxSecurityFirewallFilterAssignmentsCreateRequest

`func NewPluginsNetboxSecurityFirewallFilterAssignmentsCreateRequest(firewallFilter FirewallFilterAssignmentRequestFirewallFilter, assignedObjectType string, assignedObjectId int64, ) *PluginsNetboxSecurityFirewallFilterAssignmentsCreateRequest`

NewPluginsNetboxSecurityFirewallFilterAssignmentsCreateRequest instantiates a new PluginsNetboxSecurityFirewallFilterAssignmentsCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsNetboxSecurityFirewallFilterAssignmentsCreateRequestWithDefaults

`func NewPluginsNetboxSecurityFirewallFilterAssignmentsCreateRequestWithDefaults() *PluginsNetboxSecurityFirewallFilterAssignmentsCreateRequest`

NewPluginsNetboxSecurityFirewallFilterAssignmentsCreateRequestWithDefaults instantiates a new PluginsNetboxSecurityFirewallFilterAssignmentsCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetFirewallFilter

`func (o *PluginsNetboxSecurityFirewallFilterAssignmentsCreateRequest) GetFirewallFilter() FirewallFilterAssignmentRequestFirewallFilter`

GetFirewallFilter returns the FirewallFilter field if non-nil, zero value otherwise.

### GetFirewallFilterOk

`func (o *PluginsNetboxSecurityFirewallFilterAssignmentsCreateRequest) GetFirewallFilterOk() (*FirewallFilterAssignmentRequestFirewallFilter, bool)`

GetFirewallFilterOk returns a tuple with the FirewallFilter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirewallFilter

`func (o *PluginsNetboxSecurityFirewallFilterAssignmentsCreateRequest) SetFirewallFilter(v FirewallFilterAssignmentRequestFirewallFilter)`

SetFirewallFilter sets FirewallFilter field to given value.


### GetAssignedObjectType

`func (o *PluginsNetboxSecurityFirewallFilterAssignmentsCreateRequest) GetAssignedObjectType() string`

GetAssignedObjectType returns the AssignedObjectType field if non-nil, zero value otherwise.

### GetAssignedObjectTypeOk

`func (o *PluginsNetboxSecurityFirewallFilterAssignmentsCreateRequest) GetAssignedObjectTypeOk() (*string, bool)`

GetAssignedObjectTypeOk returns a tuple with the AssignedObjectType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectType

`func (o *PluginsNetboxSecurityFirewallFilterAssignmentsCreateRequest) SetAssignedObjectType(v string)`

SetAssignedObjectType sets AssignedObjectType field to given value.


### GetAssignedObjectId

`func (o *PluginsNetboxSecurityFirewallFilterAssignmentsCreateRequest) GetAssignedObjectId() int64`

GetAssignedObjectId returns the AssignedObjectId field if non-nil, zero value otherwise.

### GetAssignedObjectIdOk

`func (o *PluginsNetboxSecurityFirewallFilterAssignmentsCreateRequest) GetAssignedObjectIdOk() (*int64, bool)`

GetAssignedObjectIdOk returns a tuple with the AssignedObjectId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAssignedObjectId

`func (o *PluginsNetboxSecurityFirewallFilterAssignmentsCreateRequest) SetAssignedObjectId(v int64)`

SetAssignedObjectId sets AssignedObjectId field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


