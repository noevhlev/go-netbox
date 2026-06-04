# PluginsNetboxSecurityAddressSetsCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Identifier** | Pointer to **NullableString** |  | [optional] 
**Addresses** | Pointer to [**[]BriefAddressRequest**](BriefAddressRequest.md) |  | [optional] 
**AddressSets** | Pointer to [**[]BriefNestedAddressSetRequest**](BriefNestedAddressSetRequest.md) |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Tenant** | Pointer to [**NullableASNRangeRequestTenant**](ASNRangeRequestTenant.md) |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]map[string]interface{}** |  | [optional] 

## Methods

### NewPluginsNetboxSecurityAddressSetsCreateRequest

`func NewPluginsNetboxSecurityAddressSetsCreateRequest(name string, ) *PluginsNetboxSecurityAddressSetsCreateRequest`

NewPluginsNetboxSecurityAddressSetsCreateRequest instantiates a new PluginsNetboxSecurityAddressSetsCreateRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPluginsNetboxSecurityAddressSetsCreateRequestWithDefaults

`func NewPluginsNetboxSecurityAddressSetsCreateRequestWithDefaults() *PluginsNetboxSecurityAddressSetsCreateRequest`

NewPluginsNetboxSecurityAddressSetsCreateRequestWithDefaults instantiates a new PluginsNetboxSecurityAddressSetsCreateRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) SetName(v string)`

SetName sets Name field to given value.


### GetIdentifier

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) GetIdentifier() string`

GetIdentifier returns the Identifier field if non-nil, zero value otherwise.

### GetIdentifierOk

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) GetIdentifierOk() (*string, bool)`

GetIdentifierOk returns a tuple with the Identifier field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdentifier

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) SetIdentifier(v string)`

SetIdentifier sets Identifier field to given value.

### HasIdentifier

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) HasIdentifier() bool`

HasIdentifier returns a boolean if a field has been set.

### SetIdentifierNil

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) SetIdentifierNil(b bool)`

 SetIdentifierNil sets the value for Identifier to be an explicit nil

### UnsetIdentifier
`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) UnsetIdentifier()`

UnsetIdentifier ensures that no value is present for Identifier, not even an explicit nil
### GetAddresses

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) GetAddresses() []BriefAddressRequest`

GetAddresses returns the Addresses field if non-nil, zero value otherwise.

### GetAddressesOk

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) GetAddressesOk() (*[]BriefAddressRequest, bool)`

GetAddressesOk returns a tuple with the Addresses field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddresses

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) SetAddresses(v []BriefAddressRequest)`

SetAddresses sets Addresses field to given value.

### HasAddresses

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) HasAddresses() bool`

HasAddresses returns a boolean if a field has been set.

### GetAddressSets

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) GetAddressSets() []BriefNestedAddressSetRequest`

GetAddressSets returns the AddressSets field if non-nil, zero value otherwise.

### GetAddressSetsOk

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) GetAddressSetsOk() (*[]BriefNestedAddressSetRequest, bool)`

GetAddressSetsOk returns a tuple with the AddressSets field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAddressSets

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) SetAddressSets(v []BriefNestedAddressSetRequest)`

SetAddressSets sets AddressSets field to given value.

### HasAddressSets

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) HasAddressSets() bool`

HasAddressSets returns a boolean if a field has been set.

### GetDescription

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetTenant

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) GetTenant() ASNRangeRequestTenant`

GetTenant returns the Tenant field if non-nil, zero value otherwise.

### GetTenantOk

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) GetTenantOk() (*ASNRangeRequestTenant, bool)`

GetTenantOk returns a tuple with the Tenant field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenant

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) SetTenant(v ASNRangeRequestTenant)`

SetTenant sets Tenant field to given value.

### HasTenant

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) HasTenant() bool`

HasTenant returns a boolean if a field has been set.

### SetTenantNil

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) SetTenantNil(b bool)`

 SetTenantNil sets the value for Tenant to be an explicit nil

### UnsetTenant
`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) UnsetTenant()`

UnsetTenant ensures that no value is present for Tenant, not even an explicit nil
### GetComments

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) GetCustomFields() map[string]map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) GetCustomFieldsOk() (*map[string]map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) SetCustomFields(v map[string]map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *PluginsNetboxSecurityAddressSetsCreateRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


