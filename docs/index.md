---
page_title: "UzCloud Provider"
subcategory: ""
description: |-
  Manages UzCloud (https://uzcloud.uz/) resources: virtual machines, networking, storage, managed services, and more.
---

# UzCloud Provider

Manages UzCloud (https://uzcloud.uz/) resources: virtual machines, networking, storage, managed services, and more.

## Quick Start

```hcl
terraform {
  required_providers {
    uzc = {
      source  = "telecom-cloud-uzcloud/uzcloud"
      version = "~> 1.2"
    }
  }
}

provider "uzc" {
  api_token = var.uzc_api_token # or set UZC_API_TOKEN
}

resource "uzc_project" "example" {
  name = "example-project"
}

resource "uzc_virtual_machine" "example" {
  name              = "example-vm"
  cloud_provider    = "nimbo"
  project           = uzc_project.example.slug
  region            = "tashkent"
  billing_cycle     = "monthly"
  boot_source       = "image"
  template          = "ubuntu-2404"
  plan              = "optimal-line-2"
  storage_category  = "ssd-storage" # see the uzc_storage_categories data source
  blockstorage_plan = "standard-4"  # root disk plan, see uzc_plans with service "Block Storage"
  network_type      = "Isolated"
  is_public         = true
}
```

More complete, runnable scenarios (a full stack with networking, storage,
and a load balancer, among others) live under
[`examples/`](https://github.com/Telecom-Cloud-UzCloud/terraform-provider-uzcloud/tree/main/examples)
in the provider's repository, numbered roughly in order of complexity.

## Versions and the Lock File

Infrastructure code should change only when you decide it does. For this
provider, and for Terraform and every other provider you use:

- **Constrain versions.** `version = "~> 1.2"` accepts fixes and new
  features within 1.x but never a new major version; set `required_version`
  for Terraform itself as well.
- **Commit `.terraform.lock.hcl`.** It records the exact provider versions
  and their checksums, and `terraform init` checks every download against
  it. If you run Terraform on more than one platform (for example macOS
  laptops and Linux CI), record checksums for all of them:
  `terraform providers lock -platform=darwin_arm64 -platform=linux_amd64`.
- **Upgrade on purpose.** Run `terraform init -upgrade` when you choose to
  upgrade, read the changelog, and review `terraform plan` before applying.
  Do not upgrade automatically in CI.
- **Check a new release before adopting it.** It should have a matching tag,
  changelog and announcement from its publisher. A valid signature alone is
  not enough if a publisher's signing keys have been compromised.

UzCloud provider releases are built by UzCloud and signed with the UzCloud
key `638E5816C260DD6A11CB0AF3857CAE03E4F0851C`; Terraform verifies this
signature on install.

## Authentication

The provider needs a UzCloud API bearer token, set either as `api_token` in
the provider block or via the `UZC_API_TOKEN` environment variable. Tokens
are issued (and can be reissued) from the UzCloud portal under
**Profile -> API**.

### API Token Expiry

UzCloud API tokens always carry an `expires_at` and will eventually stop
working; there is no long-lived or non-expiring token option. If a
configuration that used to apply cleanly starts failing with
`401 Unauthorized`, reissue the token from the UzCloud portal before
assuming a configuration or provider bug caused it. This provider does not
attempt to detect an approaching expiry or refresh a token automatically:
plan for token rotation the same way you would for any other short-lived
credential (e.g. a scheduled reissue, or pulling a fresh token from a
secrets manager before each run).

### Environment Variables

| Provider attribute | Environment variable | Required |
| --- | --- | --- |
| `api_token` | `UZC_API_TOKEN` | Yes |
| `api_endpoint` | `UZC_API_ENDPOINT` | No (defaults to the production API) |

## Provider-Level Defaults

`project`, `region`, `cloud_provider`, and `billing_cycle` can be set once on
the provider block and are inherited by any resource that leaves its own
matching attribute unset. If neither the resource nor the provider sets a
value, `apply` fails with a validation error naming the missing attribute,
rather than sending an empty value to the API.

## Provider Limitations

UzCloud's API shapes several parts of this provider's behavior in ways
that are worth knowing about before relying on it:

- **Operations are asynchronous, and the provider waits for them.** Most
  UzCloud requests only start an operation, and most resources have no
  delete endpoint: destroying them submits a billing cancellation request.
  The provider therefore confirms every outcome by polling the API: a
  created resource must become readable (a Kubernetes cluster must also
  leave its provisioning states), an update must show the new value, and a
  deleted resource must disappear. If that does not happen within
  `operation_timeout_minutes` (default 20, or `UZC_OPERATION_TIMEOUT`), the
  run fails with an error saying what it was waiting for, instead of
  reporting a success that has not happened. `uzc_virtual_machine` keeps its
  own `create_timeout_minutes`, `update_timeout_minutes`, and
  `delete_timeout_minutes`.
- **Many attributes are immutable.** Where the API documents no update
  endpoint for a field (or for an entire resource), changing that
  attribute forces Terraform to destroy and recreate the resource rather
  than update it in place. Each resource's own documentation says which of
  its attributes behave this way.
- **Imported virtual machines keep running.** UzCloud does not report a
  VM's create-only arguments (`server`, `blockstorage_plan`, `ssh_key`, ...),
  so after `terraform import` the first apply takes them from the
  configuration and records them in place instead of replacing the VM.
- **Debug logging.** With `TF_LOG=DEBUG` the provider logs every API request
  and response; passwords, keys and kubeconfigs are masked.
- **Kubernetes clusters export their kubeconfig.** `uzc_kubernetes_cluster`
  has a sensitive `kubeconfig` attribute and the API server `endpoint`, so a
  `kubernetes` or `helm` provider can use a cluster created in the same run.

## Example Usage

```terraform
terraform {
  required_providers {
    uzc = {
      source  = "telecom-cloud-uzcloud/uzcloud"
      version = "~> 1.2"
    }
  }
}

variable "uzc_api_token" {
  description = "UzCloud API bearer token (Profile -> API in the UzCloud portal). Tokens carry an expires_at and must be reissued periodically."
  type        = string
  sensitive   = true
}

provider "uzc" {
  api_token = var.uzc_api_token

  # Optional provider-level defaults. Any resource that leaves the matching
  # attribute unset inherits the value configured here; if neither is set,
  # the provider returns a validation error naming the missing attribute.
  project        = "default"
  region         = "tashkent"
  cloud_provider = "nimbo"
  billing_cycle  = "hourly"
}
```

<!-- schema generated by tfplugindocs -->
## Schema

### Optional

- `api_endpoint` (String) Base URL of the UzCloud API. Defaults to "https://api.uzcloud.uz/api". Can also be set via the UZC_API_ENDPOINT environment variable.
- `api_token` (String, Sensitive) UzCloud API bearer token. Can also be set via the UZC_API_TOKEN environment variable. UzCloud tokens always carry an expiration (expires_at) and WILL eventually stop working: if calls that used to succeed start failing with 401 Unauthorized, the token has most likely expired; reissue it from the UzCloud portal under Profile → API.
- `billing_cycle` (String) Default billing_cycle slug inherited by resources that don't set their own `billing_cycle`.
- `cloud_provider` (String) Default cloud_provider slug inherited by resources that don't set their own `cloud_provider`.
- `max_retries` (Number) Maximum number of retries for rate-limited (429), server-error (5xx), and network-failure responses. Defaults to 3.
- `operation_timeout_minutes` (Number) How long to wait, in minutes, for UzCloud to finish an operation before failing: a created resource to appear and settle, an update to take effect, a deleted resource to disappear. Most UzCloud operations are asynchronous, so the provider polls until the result is visible through the API. Defaults to 20. Can also be set via the UZC_OPERATION_TIMEOUT environment variable. uzc_virtual_machine has its own create/update/delete timeouts.
- `project` (String) Default project slug inherited by resources that don't set their own `project`.
- `region` (String) Default region slug inherited by resources that don't set their own `region`.
- `timeout_seconds` (Number) HTTP request timeout, in seconds. Defaults to 60.
- `user_agent_suffix` (String) Optional suffix appended to the client's User-Agent header.
