Alibaba Cloud SAE Headless Architecture Terraform Module

================================================ 

# terraform-alicloud-sae-headless-architecture

English | [简体中文](https://github.com/alibabacloud-automation/terraform-alicloud-sae-headless-architecture/blob/main/README-CN.md)

Terraform module which creates a complete headless architecture solution using Alibaba Cloud Serverless App Engine (SAE). This module implements the [The Headless Architecture Solution of Alibaba Cloud (SAE)](https://www.aliyun.com/solution/tech-solution-deploy/2866912) to enable frontend-backend separation architecture with SAE applications, load balancers, and supporting infrastructure. The solution provides a scalable, serverless approach to building modern web applications with separated frontend and backend services.

## Usage

This module creates a complete SAE-based headless architecture including VPC, VSwitches, security groups, SAE namespace, applications, and load balancers. It's designed for scenarios where you need to deploy frontend and backend applications with proper separation and load balancing.

```terraform
data "alicloud_regions" "current" {
  current = true
}

resource "random_string" "suffix" {
  length  = 8
  lower   = true
  upper   = false
  numeric = false
  special = false
}

module "sae_headless_architecture" {
  source = "alibabacloud-automation/sae-headless-architecture/alicloud"

  # Common naming
  common_name = "sae-headless-${random_string.suffix.result}"

  # VPC configuration
  vpc_config = {
    cidr_block = "192.168.0.0/16"
  }

  # VSwitch configurations
  vswitches_config = {
    "vswitch-1" = {
      cidr_block = "192.168.1.0/24"
      zone_index = 0
    }
    "vswitch-2" = {
      cidr_block = "192.168.2.0/24"
      zone_index = 0
    }
  }

  # Security groups configuration
  security_groups_config = {
    "frontend" = {
      description = "Security group for frontend applications"
    }
    "backend" = {
      description = "Security group for backend applications"
    }
  }

  # SAE namespace configuration
  sae_namespace_config = {
    namespace_id              = "${data.alicloud_regions.current.regions[0].id}:${random_string.suffix.result}"
    enable_micro_registration = false
  }

  # SAE applications configuration
  sae_applications_config = {
    "backend" = {
      security_group_key   = "backend"
      vswitch_keys         = ["vswitch-2"]
      replicas             = "2"
      cpu                  = "500"
      memory               = "2048"
      package_type         = "Image"
      image_url            = "registry.${data.alicloud_regions.current.regions[0].id}.aliyuncs.com/sae-serverless-demo/sae-demo:web-springboot-hellosae-v1.0"
      programming_language = "java"
    }
    "frontend" = {
      security_group_key   = "frontend"
      vswitch_keys         = ["vswitch-1"]
      replicas             = "2"
      cpu                  = "500"
      memory               = "2048"
      package_type         = "Image"
      image_url            = "registry.${data.alicloud_regions.current.regions[0].id}.aliyuncs.com/sae-serverless-demo/sae-demo:web-dashboard-hellosae-v1.0"
      programming_language = "other"
      mount_config_map     = true
    }
  }

  # SLB load balancers configuration
  slb_load_balancers_config = {
    "backend" = {
      vswitch_key        = "vswitch-2"
      load_balancer_spec = "slb.s2.small"
      address_type       = "intranet"
    }
    "frontend" = {
      vswitch_key        = "vswitch-1"
      load_balancer_spec = "slb.s2.small"
      address_type       = "internet"
    }
  }

  # SAE internet SLB configuration
  sae_internet_slb_config = {
    "frontend" = {
      app_key     = "frontend"
      slb_key     = "frontend"
      protocol    = "HTTP"
      port        = 80
      target_port = 80
    }
  }

  # SAE intranet SLB configuration
  sae_intranet_slb_config = {
    "backend" = {
      app_key     = "backend"
      slb_key     = "backend"
      protocol    = "HTTP"
      port        = 8080
      target_port = 8080
    }
  }
}
```

## Examples

* [Complete Example](https://github.com/alibabacloud-automation/terraform-alicloud-sae-headless-architecture/tree/main/examples/complete)

<!-- BEGIN_TF_DOCS -->
<!-- END_TF_DOCS -->

## Submit Issues

If you have any problems when using this module, please opening
a [provider issue](https://github.com/aliyun/terraform-provider-alicloud/issues/new) and let us know.

**Note:** There does not recommend opening an issue on this repo.

## Authors

Created and maintained by Alibaba Cloud Terraform Team(terraform@alibabacloud.com).

## License

MIT Licensed. See LICENSE for full details.

## Reference

* [Terraform-Provider-Alicloud Github](https://github.com/aliyun/terraform-provider-alicloud)
* [Terraform-Provider-Alicloud Release](https://releases.hashicorp.com/terraform-provider-alicloud/)
* [Terraform-Provider-Alicloud Docs](https://registry.terraform.io/providers/aliyun/alicloud/latest/docs)