# PluginsNetboxSecurityApplicationsCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Identifier** | Pointer to **NullableString** |  | [optional] 
**ApplicationItems** | Pointer to [**[]BriefApplicationItemRequest**](BriefApplicationItemRequest.md) |  | [optional] 
**Protocol** | Pointer to [**[]ApplicationProtocolInner**](ApplicationProtocolInner.md) |  | [optional] [default to []]
**DestinationPorts** | Pointer to **[]int32** |  | [optional] [default to []]
**SourcePorts** | Pointer to **[]int32** |  | [optional] [default to []]
**Description** | Pointer to **string** |  | [optional] 
**Tenant** | Pointer to [**NullableASNRangeRequestTenant**](ASNRangeRequestTenant.md) |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]map[string]interface{}** |  | [optional] 

## Methods

### NewPluginsNetboxSecurityApplicationsCreateRequest

`func NewPluginsNetboxSecurityApplicationsCreateRequest(name string, ) *PluginsNetboxSecurityApplicationsCreateRequest`

NewPluginsNetboxSecurityApplicationsCreateRequest instantiates a new PluginsNetboxSecurityApplicationsCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsNetboxSecurityApplicationsCreateRequestWithDefaults

`func NewPluginsNetboxSecurityApplicationsCreateRequestWithDefaults() *PluginsNetboxSecurityApplicationsCreateRequest`

NewPluginsNetboxSecurityApplicationsCreateRequestWithDefaults instantiates a new PluginsNetboxSecurityApplicationsCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) SetName(v string)`

SetName sets Name field to given value.


### GetIdentifier

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *PluginsNetboxSecurityApplicationsCreateRequest) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetApplicationItems

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) GetApplicationItems() []BriefApplicationItemRequest`

GetApplicationItems returns the ApplicationItems field if non-nil, zero value otherwise.

### GetApplicationItemsOk

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) GetApplicationItemsOk() (*[]BriefApplicationItemRequest, bool)`

GetApplicationItemsOk returns a tuple with the ApplicationItems field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApplicationItems

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) SetApplicationItems(v []BriefApplicationItemRequest)`

SetApplicationItems sets ApplicationItems field to given value.

### HasApplicationItems

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) HasApplicationItems() bool`

HasApplicationItems returns a boolean if a field has been set.

### SetApplicationItemsNil

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) SetApplicationItemsNil(b bool)`

 SetApplicationItemsNil sets the value for ApplicationItems to be an explicit nil

### UnsetApplicationItems
`func (o *PluginsNetboxSecurityApplicationsCreateRequest) UnsetApplicationItems()`

UnsetApplicationItems ensures that no value is present for ApplicationItems, not even an explicit nil
### GetProtocol

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) GetProtocol() []ApplicationProtocolInner`

GetProtocol returns the Protocol field if non-nil, zero value otherwise.

### GetProtocolOk

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) GetProtocolOk() (*[]ApplicationProtocolInner, bool)`

GetProtocolOk returns a tuple with the Protocol field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProtocol

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) SetProtocol(v []ApplicationProtocolInner)`

SetProtocol sets Protocol field to given value.

### HasProtocol

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) HasProtocol() bool`

HasProtocol returns a boolean if a field has been set.

### GetDestinationPorts

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) GetDestinationPorts() []int32`

GetDestinationPorts returns the DestinationPorts field if non-nil, zero value otherwise.

### GetDestinationPortsOk

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) GetDestinationPortsOk() (*[]int32, bool)`

GetDestinationPortsOk returns a tuple with the DestinationPorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDestinationPorts

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) SetDestinationPorts(v []int32)`

SetDestinationPorts sets DestinationPorts field to given value.

### HasDestinationPorts

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) HasDestinationPorts() bool`

HasDestinationPorts returns a boolean if a field has been set.

### GetSourcePorts

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) GetSourcePorts() []int32`

GetSourcePorts returns the SourcePorts field if non-nil, zero value otherwise.

### GetSourcePortsOk

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) GetSourcePortsOk() (*[]int32, bool)`

GetSourcePortsOk returns a tuple with the SourcePorts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSourcePorts

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) SetSourcePorts(v []int32)`

SetSourcePorts sets SourcePorts field to given value.

### HasSourcePorts

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) HasSourcePorts() bool`

HasSourcePorts returns a boolean if a field has been set.

### GetDescription

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetTenant

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) GetTenant() ASNRangeRequestTenant`

GetTenant returns the Tenant field if non-nil, zero value otherwise.

### GetTenantOk

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) GetTenantOk() (*ASNRangeRequestTenant, bool)`

GetTenantOk returns a tuple with the Tenant field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenant

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) SetTenant(v ASNRangeRequestTenant)`

SetTenant sets Tenant field to given value.

### HasTenant

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) HasTenant() bool`

HasTenant returns a boolean if a field has been set.

### SetTenantNil

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) SetTenantNil(b bool)`

 SetTenantNil sets the value for Tenant to be an explicit nil

### UnsetTenant
`func (o *PluginsNetboxSecurityApplicationsCreateRequest) UnsetTenant()`

UnsetTenant ensures that no value is present for Tenant, not even an explicit nil
### GetComments

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) GetCustomFields() map[string]map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) GetCustomFieldsOk() (*map[string]map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) SetCustomFields(v map[string]map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *PluginsNetboxSecurityApplicationsCreateRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


