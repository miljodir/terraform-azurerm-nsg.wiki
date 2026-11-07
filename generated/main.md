<!--
Replace this comment with an introduction about the module!
Text and markdown up here will be preserved over time,
while the rest of the wiki page is generated from the release process.
-->

<!-- WARNING: Sections below this comment will be replaced and/or added to automatically. -->

<!-- BEGIN DOCS -->
# Module Location
To use this module in your Terraform, use the below source value.

```hcl
module "main" {
  source = "git@github.com:miljodir/terraform-azurerm-nsg?ref=1.4.1"

  # also any inputs for the module (see below)
}
```

# Module Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | ~> 1.5 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | >= 4.0, < 6.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | >= 4.0, < 6.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [azurerm_network_security_group.nsg](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/network_security_group) | resource |
| [azurerm_network_security_rule.custom_rules_for](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/network_security_rule) | resource |
| [azurerm_network_security_rule.default_rules_for](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/network_security_rule) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | Name of the resource group | `string` | n/a | yes |
| <a name="input_allow_azure_load_balancer_inbound"></a> [allow\_azure\_load\_balancer\_inbound](#input\_allow\_azure\_load\_balancer\_inbound) | Allow AzureLoadBalancer health probes. Null defaults to whether security\_group\_name starts with lowercase p; explicit true or false overrides the name-based default. Unnecessary if custom rules already permit required probes. Ignored when disable\_microsegmentation is true. | `bool` | `null` | no |
| <a name="input_custom_rules"></a> [custom\_rules](#input\_custom\_rules) | Security rules for the network security group using this format name = [priority, direction, access, protocol, source\_port\_range, destination\_port\_range, source\_address\_prefix, destination\_address\_prefix, description]. Omitted or null source\_port\_range defaults to '*'; comma-separated source ports and ranges are split and trimmed. | `any` | `[]` | no |
| <a name="input_disable_microsegmentation"></a> [disable\_microsegmentation](#input\_disable\_microsegmentation) | Disable microsegmentation between subnets? Should only be used if necessary. Defaults to false. | `bool` | `false` | no |
| <a name="input_location"></a> [location](#input\_location) | Location (Azure Region) for the network security group. | `string` | `"norwayeast"` | no |
| <a name="input_security_group_name"></a> [security\_group\_name](#input\_security\_group\_name) | Network security group name | `string` | `"nsg"` | no |
| <a name="input_subnets"></a> [subnets](#input\_subnets) | A map of subnet names to CIDR ranges in the virtual network, for use in NSG rules | `map(string)` | `{}` | no |
| <a name="input_tags"></a> [tags](#input\_tags) | The tags to associate with your network security group. | `map(string)` | `{}` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_network_security_group_id"></a> [network\_security\_group\_id](#output\_network\_security\_group\_id) | n/a |
| <a name="output_network_security_group_name"></a> [network\_security\_group\_name](#output\_network\_security\_group\_name) | n/a |
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## 1.4.1 (2026-11-07)
* PR [#9](https://github.com/miljodir/terraform-azurerm-nsg/pull/9) - Fix null custom-rule source port defaults

```
Fixed custom NSG rules with an explicitly null source_port_range failing during planning. Omitted and null source ports now consistently default to '*', while explicit wildcard, empty-string and comma-separated source ports retain their existing behavior. Test files are excluded from module release detection.
```

## 1.4.0 (2026-11-07)
* PR [#8](https://github.com/miljodir/terraform-azurerm-nsg/pull/8) - feat: default LB probes from names and remove GatewayManager rule

```
Remove the module-managed GatewayManager inbound rule; consumers requiring standard Application Gateway v2 infrastructure access must supply custom rules (see README example). Azure Load Balancer probes now default on only when the NSG name starts with lowercase p; allow_azure_load_balancer_inbound defaults to null, with explicit true/false overrides. DenyAllInbound, probe priority 4095, and disable_microsegmentation behavior are unchanged. COMPATIBILITY WARNING (minor release): non-p probe consumers must explicitly allow required traffic, and all GatewayManager consumers must supply custom rules before upgrading. Older VNet 1.4.1/2.0.1 can resolve this NSG update via ~> 1.0 without a VNet upgrade but do not expose the override or resolve it from the VNet name. Review custom denies and duplicate rule ownership during migration.
```

## 1.3.0 (2026-07-29)
* PR [#6](https://github.com/miljodir/terraform-azurerm-nsg/pull/6) - Multi-repo update: support azurerm 5.0

```
Upgrades the module's constraints to work with azurerm 5.0
Fixes breaking changes in the upgrade (if any)
```

## 1.2.0 (2026-02-25)
* PR [#5](https://github.com/miljodir/terraform-azurerm-nsg/pull/5) - ipam-subnet-nsg-logic

```
Accept map var.subnets which can be used in NSG rules to specify (key) name of source/destination subnet instead of IP range directly. This allows for a more flexible setup that works well with IPAM.
```

## 1.1.1 (2024-09-02)
* PR [#3](https://github.com/miljodir/terraform-azurerm-nsg/pull/3) - Multi-repo update: Ensure terraform uses azurerm 4.0 provider

```
Preparation for 4.0 upgrade
```

## 1.1.0 (2024-03-13)
* PR [#2](https://github.com/miljodir/terraform-azurerm-nsg/pull/2) - Remove possibility to run something apart from for_each on nsg rules

```
Removes support for non for-each rules as these cause issues when being shuffled around.
```

## 1.0.0 (2023-11-30)
* PR [#1](https://github.com/miljodir/terraform-azurerm-nsg/pull/1) - Add outline for v1 module

```
Creates v1 tag of existing module
```