# PatchedWritableBGPSessionRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Status** | Pointer to [**BGPSessionStatusValue**](BGPSessionStatusValue.md) |  | [optional] 
**Site** | Pointer to [**NullableBGPSessionRequestSite**](BGPSessionRequestSite.md) |  | [optional] 
**Tenant** | Pointer to [**NullableASNRangeRequestTenant**](ASNRangeRequestTenant.md) |  | [optional] 
**Device** | Pointer to [**NullableAssetRequestDevice**](AssetRequestDevice.md) |  | [optional] 
**Virtualmachine** | Pointer to [**NullableBGPSessionRequestVirtualmachine**](BGPSessionRequestVirtualmachine.md) |  | [optional] 
**LocalAddress** | Pointer to [**BGPSessionRequestLocalAddress**](BGPSessionRequestLocalAddress.md) |  | [optional] 
**RemoteAddress** | Pointer to [**BGPSessionRequestLocalAddress**](BGPSessionRequestLocalAddress.md) |  | [optional] 
**LocalAs** | Pointer to [**BGPSessionRequestLocalAs**](BGPSessionRequestLocalAs.md) |  | [optional] 
**RemoteAs** | Pointer to [**BGPSessionRequestLocalAs**](BGPSessionRequestLocalAs.md) |  | [optional] 
**RemoteAsMacro** | Pointer to **NullableString** |  | [optional] 
**PeerGroup** | Pointer to [**NullableBGPSessionRequestPeerGroup**](BGPSessionRequestPeerGroup.md) |  | [optional] 
**ImportPolicies** | Pointer to **[]int32** |  | [optional] 
**ExportPolicies** | Pointer to **[]int32** |  | [optional] 
**MaxPrefixes** | Pointer to **NullableInt32** |  | [optional] 
**PrefixListIn** | Pointer to [**NullableBGPSessionRequestPrefixListIn**](BGPSessionRequestPrefixListIn.md) |  | [optional] 
**PrefixListOut** | Pointer to [**NullableBGPSessionRequestPrefixListIn**](BGPSessionRequestPrefixListIn.md) |  | [optional] 
**Name** | Pointer to **NullableString** |  | [optional] 
**Description** | Pointer to **string** |  | [optional] 
**Comments** | Pointer to **string** |  | [optional] 
**Tags** | Pointer to [**[]NestedTagRequest**](NestedTagRequest.md) |  | [optional] 
**CustomFields** | Pointer to **map[string]interface{}** |  | [optional] 

## Methods

### NewPatchedWritableBGPSessionRequest

`func NewPatchedWritableBGPSessionRequest() *PatchedWritableBGPSessionRequest`

NewPatchedWritableBGPSessionRequest instantiates a new PatchedWritableBGPSessionRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPatchedWritableBGPSessionRequestWithDefaults

`func NewPatchedWritableBGPSessionRequestWithDefaults() *PatchedWritableBGPSessionRequest`

NewPatchedWritableBGPSessionRequestWithDefaults instantiates a new PatchedWritableBGPSessionRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStatus

`func (o *PatchedWritableBGPSessionRequest) GetStatus() BGPSessionStatusValue`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *PatchedWritableBGPSessionRequest) GetStatusOk() (*BGPSessionStatusValue, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *PatchedWritableBGPSessionRequest) SetStatus(v BGPSessionStatusValue)`

SetStatus sets Status field to given value.

### HasStatus

`func (o *PatchedWritableBGPSessionRequest) HasStatus() bool`

HasStatus returns a boolean if a field has been set.

### GetSite

`func (o *PatchedWritableBGPSessionRequest) GetSite() BGPSessionRequestSite`

GetSite returns the Site field if non-nil, zero value otherwise.

### GetSiteOk

`func (o *PatchedWritableBGPSessionRequest) GetSiteOk() (*BGPSessionRequestSite, bool)`

GetSiteOk returns a tuple with the Site field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSite

`func (o *PatchedWritableBGPSessionRequest) SetSite(v BGPSessionRequestSite)`

SetSite sets Site field to given value.

### HasSite

`func (o *PatchedWritableBGPSessionRequest) HasSite() bool`

HasSite returns a boolean if a field has been set.

### SetSiteNil

`func (o *PatchedWritableBGPSessionRequest) SetSiteNil(b bool)`

 SetSiteNil sets the value for Site to be an explicit nil

### UnsetSite
`func (o *PatchedWritableBGPSessionRequest) UnsetSite()`

UnsetSite ensures that no value is present for Site, not even an explicit nil
### GetTenant

`func (o *PatchedWritableBGPSessionRequest) GetTenant() ASNRangeRequestTenant`

GetTenant returns the Tenant field if non-nil, zero value otherwise.

### GetTenantOk

`func (o *PatchedWritableBGPSessionRequest) GetTenantOk() (*ASNRangeRequestTenant, bool)`

GetTenantOk returns a tuple with the Tenant field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTenant

`func (o *PatchedWritableBGPSessionRequest) SetTenant(v ASNRangeRequestTenant)`

SetTenant sets Tenant field to given value.

### HasTenant

`func (o *PatchedWritableBGPSessionRequest) HasTenant() bool`

HasTenant returns a boolean if a field has been set.

### SetTenantNil

`func (o *PatchedWritableBGPSessionRequest) SetTenantNil(b bool)`

 SetTenantNil sets the value for Tenant to be an explicit nil

### UnsetTenant
`func (o *PatchedWritableBGPSessionRequest) UnsetTenant()`

UnsetTenant ensures that no value is present for Tenant, not even an explicit nil
### GetDevice

`func (o *PatchedWritableBGPSessionRequest) GetDevice() AssetRequestDevice`

GetDevice returns the Device field if non-nil, zero value otherwise.

### GetDeviceOk

`func (o *PatchedWritableBGPSessionRequest) GetDeviceOk() (*AssetRequestDevice, bool)`

GetDeviceOk returns a tuple with the Device field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDevice

`func (o *PatchedWritableBGPSessionRequest) SetDevice(v AssetRequestDevice)`

SetDevice sets Device field to given value.

### HasDevice

`func (o *PatchedWritableBGPSessionRequest) HasDevice() bool`

HasDevice returns a boolean if a field has been set.

### SetDeviceNil

`func (o *PatchedWritableBGPSessionRequest) SetDeviceNil(b bool)`

 SetDeviceNil sets the value for Device to be an explicit nil

### UnsetDevice
`func (o *PatchedWritableBGPSessionRequest) UnsetDevice()`

UnsetDevice ensures that no value is present for Device, not even an explicit nil
### GetVirtualmachine

`func (o *PatchedWritableBGPSessionRequest) GetVirtualmachine() BGPSessionRequestVirtualmachine`

GetVirtualmachine returns the Virtualmachine field if non-nil, zero value otherwise.

### GetVirtualmachineOk

`func (o *PatchedWritableBGPSessionRequest) GetVirtualmachineOk() (*BGPSessionRequestVirtualmachine, bool)`

GetVirtualmachineOk returns a tuple with the Virtualmachine field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVirtualmachine

`func (o *PatchedWritableBGPSessionRequest) SetVirtualmachine(v BGPSessionRequestVirtualmachine)`

SetVirtualmachine sets Virtualmachine field to given value.

### HasVirtualmachine

`func (o *PatchedWritableBGPSessionRequest) HasVirtualmachine() bool`

HasVirtualmachine returns a boolean if a field has been set.

### SetVirtualmachineNil

`func (o *PatchedWritableBGPSessionRequest) SetVirtualmachineNil(b bool)`

 SetVirtualmachineNil sets the value for Virtualmachine to be an explicit nil

### UnsetVirtualmachine
`func (o *PatchedWritableBGPSessionRequest) UnsetVirtualmachine()`

UnsetVirtualmachine ensures that no value is present for Virtualmachine, not even an explicit nil
### GetLocalAddress

`func (o *PatchedWritableBGPSessionRequest) GetLocalAddress() BGPSessionRequestLocalAddress`

GetLocalAddress returns the LocalAddress field if non-nil, zero value otherwise.

### GetLocalAddressOk

`func (o *PatchedWritableBGPSessionRequest) GetLocalAddressOk() (*BGPSessionRequestLocalAddress, bool)`

GetLocalAddressOk returns a tuple with the LocalAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocalAddress

`func (o *PatchedWritableBGPSessionRequest) SetLocalAddress(v BGPSessionRequestLocalAddress)`

SetLocalAddress sets LocalAddress field to given value.

### HasLocalAddress

`func (o *PatchedWritableBGPSessionRequest) HasLocalAddress() bool`

HasLocalAddress returns a boolean if a field has been set.

### GetRemoteAddress

`func (o *PatchedWritableBGPSessionRequest) GetRemoteAddress() BGPSessionRequestLocalAddress`

GetRemoteAddress returns the RemoteAddress field if non-nil, zero value otherwise.

### GetRemoteAddressOk

`func (o *PatchedWritableBGPSessionRequest) GetRemoteAddressOk() (*BGPSessionRequestLocalAddress, bool)`

GetRemoteAddressOk returns a tuple with the RemoteAddress field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemoteAddress

`func (o *PatchedWritableBGPSessionRequest) SetRemoteAddress(v BGPSessionRequestLocalAddress)`

SetRemoteAddress sets RemoteAddress field to given value.

### HasRemoteAddress

`func (o *PatchedWritableBGPSessionRequest) HasRemoteAddress() bool`

HasRemoteAddress returns a boolean if a field has been set.

### GetLocalAs

`func (o *PatchedWritableBGPSessionRequest) GetLocalAs() BGPSessionRequestLocalAs`

GetLocalAs returns the LocalAs field if non-nil, zero value otherwise.

### GetLocalAsOk

`func (o *PatchedWritableBGPSessionRequest) GetLocalAsOk() (*BGPSessionRequestLocalAs, bool)`

GetLocalAsOk returns a tuple with the LocalAs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLocalAs

`func (o *PatchedWritableBGPSessionRequest) SetLocalAs(v BGPSessionRequestLocalAs)`

SetLocalAs sets LocalAs field to given value.

### HasLocalAs

`func (o *PatchedWritableBGPSessionRequest) HasLocalAs() bool`

HasLocalAs returns a boolean if a field has been set.

### GetRemoteAs

`func (o *PatchedWritableBGPSessionRequest) GetRemoteAs() BGPSessionRequestLocalAs`

GetRemoteAs returns the RemoteAs field if non-nil, zero value otherwise.

### GetRemoteAsOk

`func (o *PatchedWritableBGPSessionRequest) GetRemoteAsOk() (*BGPSessionRequestLocalAs, bool)`

GetRemoteAsOk returns a tuple with the RemoteAs field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemoteAs

`func (o *PatchedWritableBGPSessionRequest) SetRemoteAs(v BGPSessionRequestLocalAs)`

SetRemoteAs sets RemoteAs field to given value.

### HasRemoteAs

`func (o *PatchedWritableBGPSessionRequest) HasRemoteAs() bool`

HasRemoteAs returns a boolean if a field has been set.

### GetRemoteAsMacro

`func (o *PatchedWritableBGPSessionRequest) GetRemoteAsMacro() string`

GetRemoteAsMacro returns the RemoteAsMacro field if non-nil, zero value otherwise.

### GetRemoteAsMacroOk

`func (o *PatchedWritableBGPSessionRequest) GetRemoteAsMacroOk() (*string, bool)`

GetRemoteAsMacroOk returns a tuple with the RemoteAsMacro field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRemoteAsMacro

`func (o *PatchedWritableBGPSessionRequest) SetRemoteAsMacro(v string)`

SetRemoteAsMacro sets RemoteAsMacro field to given value.

### HasRemoteAsMacro

`func (o *PatchedWritableBGPSessionRequest) HasRemoteAsMacro() bool`

HasRemoteAsMacro returns a boolean if a field has been set.

### SetRemoteAsMacroNil

`func (o *PatchedWritableBGPSessionRequest) SetRemoteAsMacroNil(b bool)`

 SetRemoteAsMacroNil sets the value for RemoteAsMacro to be an explicit nil

### UnsetRemoteAsMacro
`func (o *PatchedWritableBGPSessionRequest) UnsetRemoteAsMacro()`

UnsetRemoteAsMacro ensures that no value is present for RemoteAsMacro, not even an explicit nil
### GetPeerGroup

`func (o *PatchedWritableBGPSessionRequest) GetPeerGroup() BGPSessionRequestPeerGroup`

GetPeerGroup returns the PeerGroup field if non-nil, zero value otherwise.

### GetPeerGroupOk

`func (o *PatchedWritableBGPSessionRequest) GetPeerGroupOk() (*BGPSessionRequestPeerGroup, bool)`

GetPeerGroupOk returns a tuple with the PeerGroup field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPeerGroup

`func (o *PatchedWritableBGPSessionRequest) SetPeerGroup(v BGPSessionRequestPeerGroup)`

SetPeerGroup sets PeerGroup field to given value.

### HasPeerGroup

`func (o *PatchedWritableBGPSessionRequest) HasPeerGroup() bool`

HasPeerGroup returns a boolean if a field has been set.

### SetPeerGroupNil

`func (o *PatchedWritableBGPSessionRequest) SetPeerGroupNil(b bool)`

 SetPeerGroupNil sets the value for PeerGroup to be an explicit nil

### UnsetPeerGroup
`func (o *PatchedWritableBGPSessionRequest) UnsetPeerGroup()`

UnsetPeerGroup ensures that no value is present for PeerGroup, not even an explicit nil
### GetImportPolicies

`func (o *PatchedWritableBGPSessionRequest) GetImportPolicies() []*int32`

GetImportPolicies returns the ImportPolicies field if non-nil, zero value otherwise.

### GetImportPoliciesOk

`func (o *PatchedWritableBGPSessionRequest) GetImportPoliciesOk() (*[]*int32, bool)`

GetImportPoliciesOk returns a tuple with the ImportPolicies field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetImportPolicies

`func (o *PatchedWritableBGPSessionRequest) SetImportPolicies(v []*int32)`

SetImportPolicies sets ImportPolicies field to given value.

### HasImportPolicies

`func (o *PatchedWritableBGPSessionRequest) HasImportPolicies() bool`

HasImportPolicies returns a boolean if a field has been set.

### GetExportPolicies

`func (o *PatchedWritableBGPSessionRequest) GetExportPolicies() []*int32`

GetExportPolicies returns the ExportPolicies field if non-nil, zero value otherwise.

### GetExportPoliciesOk

`func (o *PatchedWritableBGPSessionRequest) GetExportPoliciesOk() (*[]*int32, bool)`

GetExportPoliciesOk returns a tuple with the ExportPolicies field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExportPolicies

`func (o *PatchedWritableBGPSessionRequest) SetExportPolicies(v []*int32)`

SetExportPolicies sets ExportPolicies field to given value.

### HasExportPolicies

`func (o *PatchedWritableBGPSessionRequest) HasExportPolicies() bool`

HasExportPolicies returns a boolean if a field has been set.

### GetMaxPrefixes

`func (o *PatchedWritableBGPSessionRequest) GetMaxPrefixes() int32`

GetMaxPrefixes returns the MaxPrefixes field if non-nil, zero value otherwise.

### GetMaxPrefixesOk

`func (o *PatchedWritableBGPSessionRequest) GetMaxPrefixesOk() (*int32, bool)`

GetMaxPrefixesOk returns a tuple with the MaxPrefixes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxPrefixes

`func (o *PatchedWritableBGPSessionRequest) SetMaxPrefixes(v int32)`

SetMaxPrefixes sets MaxPrefixes field to given value.

### HasMaxPrefixes

`func (o *PatchedWritableBGPSessionRequest) HasMaxPrefixes() bool`

HasMaxPrefixes returns a boolean if a field has been set.

### SetMaxPrefixesNil

`func (o *PatchedWritableBGPSessionRequest) SetMaxPrefixesNil(b bool)`

 SetMaxPrefixesNil sets the value for MaxPrefixes to be an explicit nil

### UnsetMaxPrefixes
`func (o *PatchedWritableBGPSessionRequest) UnsetMaxPrefixes()`

UnsetMaxPrefixes ensures that no value is present for MaxPrefixes, not even an explicit nil
### GetPrefixListIn

`func (o *PatchedWritableBGPSessionRequest) GetPrefixListIn() BGPSessionRequestPrefixListIn`

GetPrefixListIn returns the PrefixListIn field if non-nil, zero value otherwise.

### GetPrefixListInOk

`func (o *PatchedWritableBGPSessionRequest) GetPrefixListInOk() (*BGPSessionRequestPrefixListIn, bool)`

GetPrefixListInOk returns a tuple with the PrefixListIn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrefixListIn

`func (o *PatchedWritableBGPSessionRequest) SetPrefixListIn(v BGPSessionRequestPrefixListIn)`

SetPrefixListIn sets PrefixListIn field to given value.

### HasPrefixListIn

`func (o *PatchedWritableBGPSessionRequest) HasPrefixListIn() bool`

HasPrefixListIn returns a boolean if a field has been set.

### SetPrefixListInNil

`func (o *PatchedWritableBGPSessionRequest) SetPrefixListInNil(b bool)`

 SetPrefixListInNil sets the value for PrefixListIn to be an explicit nil

### UnsetPrefixListIn
`func (o *PatchedWritableBGPSessionRequest) UnsetPrefixListIn()`

UnsetPrefixListIn ensures that no value is present for PrefixListIn, not even an explicit nil
### GetPrefixListOut

`func (o *PatchedWritableBGPSessionRequest) GetPrefixListOut() BGPSessionRequestPrefixListIn`

GetPrefixListOut returns the PrefixListOut field if non-nil, zero value otherwise.

### GetPrefixListOutOk

`func (o *PatchedWritableBGPSessionRequest) GetPrefixListOutOk() (*BGPSessionRequestPrefixListIn, bool)`

GetPrefixListOutOk returns a tuple with the PrefixListOut field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrefixListOut

`func (o *PatchedWritableBGPSessionRequest) SetPrefixListOut(v BGPSessionRequestPrefixListIn)`

SetPrefixListOut sets PrefixListOut field to given value.

### HasPrefixListOut

`func (o *PatchedWritableBGPSessionRequest) HasPrefixListOut() bool`

HasPrefixListOut returns a boolean if a field has been set.

### SetPrefixListOutNil

`func (o *PatchedWritableBGPSessionRequest) SetPrefixListOutNil(b bool)`

 SetPrefixListOutNil sets the value for PrefixListOut to be an explicit nil

### UnsetPrefixListOut
`func (o *PatchedWritableBGPSessionRequest) UnsetPrefixListOut()`

UnsetPrefixListOut ensures that no value is present for PrefixListOut, not even an explicit nil
### GetName

`func (o *PatchedWritableBGPSessionRequest) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *PatchedWritableBGPSessionRequest) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *PatchedWritableBGPSessionRequest) SetName(v string)`

SetName sets Name field to given value.

### HasName

`func (o *PatchedWritableBGPSessionRequest) HasName() bool`

HasName returns a boolean if a field has been set.

### SetNameNil

`func (o *PatchedWritableBGPSessionRequest) SetNameNil(b bool)`

 SetNameNil sets the value for Name to be an explicit nil

### UnsetName
`func (o *PatchedWritableBGPSessionRequest) UnsetName()`

UnsetName ensures that no value is present for Name, not even an explicit nil
### GetDescription

`func (o *PatchedWritableBGPSessionRequest) GetDescription() string`

GetDescription returns the Description field if non-nil, zero value otherwise.

### GetDescriptionOk

`func (o *PatchedWritableBGPSessionRequest) GetDescriptionOk() (*string, bool)`

GetDescriptionOk returns a tuple with the Description field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDescription

`func (o *PatchedWritableBGPSessionRequest) SetDescription(v string)`

SetDescription sets Description field to given value.

### HasDescription

`func (o *PatchedWritableBGPSessionRequest) HasDescription() bool`

HasDescription returns a boolean if a field has been set.

### GetComments

`func (o *PatchedWritableBGPSessionRequest) GetComments() string`

GetComments returns the Comments field if non-nil, zero value otherwise.

### GetCommentsOk

`func (o *PatchedWritableBGPSessionRequest) GetCommentsOk() (*string, bool)`

GetCommentsOk returns a tuple with the Comments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetComments

`func (o *PatchedWritableBGPSessionRequest) SetComments(v string)`

SetComments sets Comments field to given value.

### HasComments

`func (o *PatchedWritableBGPSessionRequest) HasComments() bool`

HasComments returns a boolean if a field has been set.

### GetTags

`func (o *PatchedWritableBGPSessionRequest) GetTags() []NestedTagRequest`

GetTags returns the Tags field if non-nil, zero value otherwise.

### GetTagsOk

`func (o *PatchedWritableBGPSessionRequest) GetTagsOk() (*[]NestedTagRequest, bool)`

GetTagsOk returns a tuple with the Tags field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTags

`func (o *PatchedWritableBGPSessionRequest) SetTags(v []NestedTagRequest)`

SetTags sets Tags field to given value.

### HasTags

`func (o *PatchedWritableBGPSessionRequest) HasTags() bool`

HasTags returns a boolean if a field has been set.

### GetCustomFields

`func (o *PatchedWritableBGPSessionRequest) GetCustomFields() map[string]interface{}`

GetCustomFields returns the CustomFields field if non-nil, zero value otherwise.

### GetCustomFieldsOk

`func (o *PatchedWritableBGPSessionRequest) GetCustomFieldsOk() (*map[string]interface{}, bool)`

GetCustomFieldsOk returns a tuple with the CustomFields field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCustomFields

`func (o *PatchedWritableBGPSessionRequest) SetCustomFields(v map[string]interface{})`

SetCustomFields sets CustomFields field to given value.

### HasCustomFields

`func (o *PatchedWritableBGPSessionRequest) HasCustomFields() bool`

HasCustomFields returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


