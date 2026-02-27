阿里云 SAE 无头架构 Terraform 模块

================================================ 

# terraform-alicloud-sae-headless-architecture

[English](https://github.com/alibabacloud-automation/terraform-alicloud-sae-headless-architecture/blob/main/README.md) | 简体中文

使用阿里云 Serverless 应用引擎 (SAE) 创建完整无头架构解决方案的 Terraform 模块。该模块实现了[10分钟完成前后端分离架构升级（SAE版）](https://www.aliyun.com/solution/tech-solution-deploy/2866912)解决方案，支持前后端分离架构，包含 SAE 应用、负载均衡器和支撑基础设施。该解决方案为构建具有分离前端和后端服务的现代化 Web 应用程序提供了可扩展的无服务器方法。

## 使用方法

该模块创建基于 SAE 的完整无头架构，包括 VPC、交换机、安全组、SAE 命名空间、应用程序和负载均衡器。适用于需要部署前端和后端应用程序并实现适当分离和负载均衡的场景。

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

  # 通用命名
  common_name = "sae-headless-${random_string.suffix.result}"

  # VPC 配置
  vpc_config = {
    cidr_block = "192.168.0.0/16"
  }

  # 交换机配置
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

  # 安全组配置
  security_groups_config = {
    "frontend" = {
      description = "前端应用安全组"
    }
    "backend" = {
      description = "后端应用安全组"
    }
  }

  # SAE 命名空间配置
  sae_namespace_config = {
    namespace_id              = "${data.alicloud_regions.current.regions[0].id}:${random_string.suffix.result}"
    enable_micro_registration = false
  }

  # SAE 应用配置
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

  # SLB 负载均衡器配置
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

  # SAE 公网 SLB 配置
  sae_internet_slb_config = {
    "frontend" = {
      app_key     = "frontend"
      slb_key     = "frontend"
      protocol    = "HTTP"
      port        = 80
      target_port = 80
    }
  }

  # SAE 内网 SLB 配置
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

## 示例

* [完整示例](https://github.com/alibabacloud-automation/terraform-alicloud-sae-headless-architecture/tree/main/examples/complete)

<!-- BEGIN_TF_DOCS -->
<!-- END_TF_DOCS -->

## 提交问题

如果您在使用此模块时遇到任何问题，请提交一个 [provider issue](https://github.com/aliyun/terraform-provider-alicloud/issues/new) 并告知我们。

**注意：** 不建议在此仓库中提交问题。

## 作者

由阿里云 Terraform 团队创建和维护(terraform@alibabacloud.com)。

## 许可证

MIT 许可。有关完整详细信息，请参阅 LICENSE。

## 参考

* [Terraform-Provider-Alicloud Github](https://github.com/aliyun/terraform-provider-alicloud)
* [Terraform-Provider-Alicloud Release](https://releases.hashicorp.com/terraform-provider-alicloud/)
* [Terraform-Provider-Alicloud Docs](https://registry.terraform.io/providers/aliyun/alicloud/latest/docs)