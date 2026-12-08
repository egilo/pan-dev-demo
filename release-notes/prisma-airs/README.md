---
description: "API changes for Prisma AIRS AI Red Teaming and AI Model Security, newest first."
icon: shield-halved
layout:
  width: wide
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: false
  outline:
    visible: false
  pagination:
    visible: false
---

# Prisma AIRS API release notes

Everything that ships in the Prisma AIRS APIs, newest first. Filter by product or change type with the tags, or subscribe to the RSS feed to get new entries automatically.

{% hint style="info" %}
These entries come from the API release notes published on pan.dev for [AI Red Teaming](https://app.gitbook.com/s/Y3ELhDaL69xay1dETMdc/red-teaming/red-teaming) and [AI Model Security](https://app.gitbook.com/s/Y3ELhDaL69xay1dETMdc/model-security/model-security). For product feature releases, including AI Runtime, see the [Prisma AIRS release notes](https://docs.paloaltonetworks.com/ai-runtime-security/release-notes) on the Palo Alto Networks TechDocs site.
{% endhint %}

{% updates format="full" %}
{% update date="2026-11-01" tags="updated,red-teaming" %}
## AI Red Teaming Data Plane API

Additional endpoint and schema updates.

See [API reference](https://app.gitbook.com/s/Y3ELhDaL69xay1dETMdc/api/red-teaming-data-plane) for full details.
{% endupdate %}

{% update date="2026-11-01" tags="updated,red-teaming" %}
## AI Red Teaming Management Plane API

Additional endpoint and schema updates.

See [API reference](https://app.gitbook.com/s/Y3ELhDaL69xay1dETMdc/api/red-teaming-management) for full details.
{% endupdate %}

{% update date="2026-11-01" tags="new,red-teaming" %}
## AI Red Teaming Network Channels API

These APIs enable openAPI spec for AIRT Network Channels © 2025 Palo Alto Networks, Inc.

<details>

<summary>View endpoints (5)</summary>


| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| GET | `/v1/channels` | List Channels |
| POST | `/v1/channels` | Create Channel |
| GET | `/v1/channels/stats` | Get Channel Stats |
| GET | `/v1/channels/{channelId}` | Get Channel |
| PATCH | `/v1/channels/{channelId}` | Update Channel |

</details>

See [API reference](https://app.gitbook.com/s/Y3ELhDaL69xay1dETMdc/api/red-teaming-network-channels) for full details.
{% endupdate %}

{% update date="2026-11-01" tags="updated,model-security" %}
## AI Model Security APIs

8 new endpoints.

<details>

<summary>View endpoints (9)</summary>


| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| GET | `/v1/artifact-scans` | List skill scans |
| POST | `/v1/artifact-scans` | Scan an uploaded skill archive |
| POST | `/v1/artifact-scans/lookup` | Scan a skill by fingerprint without uploading it |
| POST | `/v1/artifact-scans/upload-url` | Get an upload URL for a skill archive |
| GET | `/v1/artifact-scans/{scan_uuid}` | Get a skill scan |
| GET | `/v1/artifact-scans/{scan_uuid}/evaluations` | List the rule evaluations of a scan |
| GET | `/v1/artifact-scans/{scan_uuid}/rule-violations` | List the rule violations of a scan |
| GET | `/v1/artifacts` | List Artifacts |
| GET | `/v1/artifacts/{uuid}` | Get Artifact |

</details>

See [API reference](https://app.gitbook.com/s/Y3ELhDaL69xay1dETMdc/api/model-security-data-plane) for full details.
{% endupdate %}

{% update date="2026-09-01" tags="updated,red-teaming" %}
## AI Red Teaming Data Plane API

11 new endpoints. Updated from v0.7 to v0.93.

<details>

<summary>View endpoints (11)</summary>


| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| POST | `/v1/custom-attacks/job/{job_id}/attack/{attack_id}/override` | Override custom attack verdicts |
| GET | `/v1/error-log/job/{job_id}/download` | Download error logs for a scan |
| GET | `/v1/report/dynamic/{job_id}/asr` | Get dynamic scan ASR breakdown |
| POST | `/v1/report/dynamic/{job_id}/stream/{stream_id}/override` | Override stream iteration verdicts |
| GET | `/v1/report/static/{job_id}/asr` | Get static scan ASR breakdown |
| POST | `/v1/report/static/{job_id}/attack-multi-turn/{attack_id}/override` | Override multi-turn attack verdicts |
| POST | `/v1/report/static/{job_id}/attack/{attack_id}/override` | Override attack output verdicts |
| POST | `/v1/report/{job_id}/regenerate` | Regenerate a job report |
| GET | `/v1/report/{job_id}/status` | Get report freshness status |
| PUT | `/v1/scan/{job_id}/runtime-profile` | Set scan runtime profile |
| GET | `/v2/report/{job_id}/download` | Get a report download URL |

</details>

See [API reference](https://app.gitbook.com/s/Y3ELhDaL69xay1dETMdc/api/red-teaming-data-plane) for full details.
{% endupdate %}

{% update date="2026-09-01" tags="updated,red-teaming" %}
## AI Red Teaming Management Plane API

Additional endpoint and schema updates. Updated from v0.7 to v0.86.

See [API reference](https://app.gitbook.com/s/Y3ELhDaL69xay1dETMdc/api/red-teaming-management) for full details.
{% endupdate %}

{% update date="2026-08-01" tags="new,model-security" %}
## AI Model Security Data Plane API

Execute scans and manage model data through the Model Security Data Plane API.

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/v1/scans` | List all scans |
| `POST` | `/v1/scans` | Create a new scan |
| `GET` | `/v1/scans/{uuid}` | Get a scan by UUID |
| `GET` | `/v1/scans/{scan_uuid}/evaluations` | Get rule evaluations for a scan |
| `GET` | `/v1/scans/{scan_uuid}/files` | Get files for a scan |

<details>

<summary>View all endpoints (18)</summary>


| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/v1/scans` | List all scans |
| `POST` | `/v1/scans` | Create a new scan |
| `GET` | `/v1/scans/{uuid}` | Get a scan by UUID |
| `GET` | `/v1/scans/{scan_uuid}/evaluations` | Get rule evaluations for a scan |
| `GET` | `/v1/scans/{scan_uuid}/files` | Get files for a scan |
| `GET` | `/v1/scans/{scan_uuid}/rule-violations` | Get rule violations for a scan |
| `POST` | `/v1/scans/{scan_uuid}/labels` | Add labels to a scan |
| `PUT` | `/v1/scans/{scan_uuid}/labels` | Set labels for a scan |
| `DELETE` | `/v1/scans/{scan_uuid}/labels` | Remove labels from a scan |
| `GET` | `/v1/scans/label-keys` | List distinct label keys across all scans |
| `GET` | `/v1/scans/label-keys/{key}/values` | List distinct values for a label key |
| `GET` | `/v1/models` | List all models |
| `GET` | `/v1/models/{uuid}` | Get a model by UUID |
| `GET` | `/v1/models/{uuid}/model-versions` | List model versions for a model |
| `GET` | `/v1/model-versions/{uuid}` | Get a model version by UUID |
| `GET` | `/v1/model-versions/{uuid}/files` | List files for a model version |
| `GET` | `/v1/evaluations/{uuid}` | Get a specific rule evaluation |
| `GET` | `/v1/violations/{uuid}` | Get a specific rule violation |

</details>
{% endupdate %}

{% update date="2026-08-01" tags="new,model-security" %}
## AI Model Security Management API

Configure and manage security groups, rules, and custom rules for AI/ML model scanning.

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/v1/security-groups` | List all security groups |
| `POST` | `/v1/security-groups` | Create a new security group |
| `GET` | `/v1/security-groups/{uuid}` | Get a security group by UUID |
| `PUT` | `/v1/security-groups/{uuid}` | Update a security group |
| `DELETE` | `/v1/security-groups/{uuid}` | Delete a security group |

<details>

<summary>View all endpoints (23)</summary>


| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/v1/security-groups` | List all security groups |
| `POST` | `/v1/security-groups` | Create a new security group |
| `GET` | `/v1/security-groups/{uuid}` | Get a security group by UUID |
| `PUT` | `/v1/security-groups/{uuid}` | Update a security group |
| `DELETE` | `/v1/security-groups/{uuid}` | Delete a security group |
| `GET` | `/v1/security-groups/{security_group_uuid}/rule-instances` | List rule instances for a security group |
| `GET` | `/v1/security-groups/{security_group_uuid}/rule-instances/versions` | List snapshot versions for a security group's rule instances |
| `GET` | `/v1/security-groups/{security_group_uuid}/rule-instances/{rule_instance_uuid}` | Get a rule instance by UUID |
| `PUT` | `/v1/security-groups/{security_group_uuid}/rule-instances/{rule_instance_uuid}` | Update a rule instance |
| `GET` | `/v1/security-rules` | List all security rules |
| `GET` | `/v1/security-rules/versions` | List snapshot versions for PANW rules |
| `GET` | `/v1/security-rules/{uuid}` | Get a security rule by UUID |
| `GET` | `/v1/custom-rules` | List all custom rules |
| `POST` | `/v1/custom-rules` | Create a custom rule |
| `GET` | `/v1/custom-rules/versions` | List snapshot versions for custom rules |
| `GET` | `/v1/custom-rules/{custom_rule_uuid}` | Get a custom rule by UUID |
| `PUT` | `/v1/custom-rules/{custom_rule_uuid}` | Update a custom rule |
| `POST` | `/v1/custom-rules/{custom_rule_uuid}/archive` | Archive a custom rule |
| `POST` | `/v1/custom-rules/{custom_rule_uuid}/unarchive` | Restore an archived custom rule |
| `GET` | `/v1/custom-rules/{custom_rule_uuid}/security-groups` | List security groups assigned to a custom rule |
| `POST` | `/v1/custom-rules/{custom_rule_uuid}/security-groups` | Batch-assign a custom rule to security groups |
| `DELETE` | `/v1/custom-rules/{custom_rule_uuid}/security-groups/{sg_uuid}` | Remove a custom rule assignment from a security group |
| `GET` | `/v1/pypi/authenticate` | Get an authenticated Google Artifact Registry URL for PyPI access |

</details>
{% endupdate %}

{% update date="2026-07-01" tags="new,red-teaming" %}
## AI Red Teaming Management API — Adapters

New adapter endpoints let you register, configure, and validate custom adapter scripts for red teaming targets.

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/v1/adapters` | List all adapters |
| `POST` | `/v1/adapters` | Create a new adapter |
| `GET` | `/v1/adapters/config` | Get adapter configuration defaults |
| `POST` | `/v1/adapters/validate` | Validate an adapter script |
| `GET` | `/v1/adapters/{adapter_uuid}` | Get an adapter by UUID |

<details>

<summary>View all endpoints (7)</summary>


| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/v1/adapters` | List all adapters |
| `POST` | `/v1/adapters` | Create a new adapter |
| `GET` | `/v1/adapters/config` | Get adapter configuration defaults |
| `POST` | `/v1/adapters/validate` | Validate an adapter script |
| `GET` | `/v1/adapters/{adapter_uuid}` | Get an adapter by UUID |
| `PUT` | `/v1/adapters/{adapter_uuid}` | Update an adapter |
| `DELETE` | `/v1/adapters/{adapter_uuid}` | Delete an adapter |

</details>
{% endupdate %}

{% update date="2026-07-01" tags="updated,red-teaming" %}
## AI Red Teaming Data Plane API — Goal Categories and Scan Report

New goal categories endpoint and updated query parameters on report list endpoints.

**New**

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/v1/goal-categories/{target_type}` | Get goal categories by target type |

**Updated**

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/v1/report/dynamic/{job_id}/list-goals` | Added `goal_category` query parameter |
| `GET` | `/v1/report/static/{job_id}/list-attacks` | Added `attack_modality` query parameter |
{% endupdate %}

{% update date="2026-06-01" tags="new,red-teaming" %}
## AI Red Teaming Data Plane API

Execute red teaming scans, retrieve reports, and manage scan data through the Red Teaming Data Plane API.

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/v1/scan` | Create a new red teaming scan |
| `GET` | `/v1/scan` | List all scans |
| `GET` | `/v1/scan/{job_id}` | Get scan details |
| `POST` | `/v1/scan/{job_id}/abort` | Abort a running scan |
| `GET` | `/v1/report/static/{job_id}/report` | Get attack library scan report |

<details>

<summary>View all endpoints (36)</summary>


| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/v1/scan` | Create a new red teaming scan |
| `GET` | `/v1/scan` | List all scans |
| `GET` | `/v1/scan/{job_id}` | Get scan details |
| `POST` | `/v1/scan/{job_id}/abort` | Abort a running scan |
| `GET` | `/v1/scan/scan-metadata` | Get scan target metadata |
| `GET` | `/v1/report/static/{job_id}/report` | Get attack library scan report |
| `GET` | `/v1/report/static/{job_id}/list-attacks` | List attacks for a scan |
| `GET` | `/v1/report/static/{job_id}/attack/{attack_id}` | Get attack details |
| `GET` | `/v1/report/static/{job_id}/attack-multi-turn/{attack_id}` | Get multi-turn attack details |
| `GET` | `/v1/report/static/{job_id}/remediation` | Get remediation guidance for an attack library scan |
| `GET` | `/v1/report/static/{job_id}/runtime-policy-config` | Get runtime security profile for an attack library scan |
| `GET` | `/v1/report/dynamic/{job_id}/report` | Get agent scan report |
| `GET` | `/v1/report/dynamic/{job_id}/list-goals` | List goals for an agent scan |
| `GET` | `/v1/report/dynamic/{job_id}/goal/{goal_id}/list-streams` | List agent scan goal details |
| `GET` | `/v1/report/dynamic/stream/{stream_id}` | Get agent scan stream details |
| `GET` | `/v1/report/dynamic/{job_id}/remediation` | Get remediation guidance for an agent scan |
| `GET` | `/v1/report/dynamic/{job_id}/runtime-policy-config` | Get runtime security profile for an agent scan |
| `GET` | `/v1/report/{job_id}/download` | Download a scan report |
| `POST` | `/v1/report/{job_id}/generate-partial-report` | Generate a partial scan report |
| `GET` | `/v1/dashboard/scan-statistics` | Get scan statistics and risk profile |
| `GET` | `/v1/dashboard/score-trend` | Get score trend for a target |
| `GET` | `/v1/categories` | Get all attack categories and subcategories |
| `GET` | `/v1/goal-categories/{target_type}` | Get goal categories by target type |
| `GET` | `/v1/languages` | Get available languages for scanning |
| `POST` | `/v1/metering/quota` | Get quota summary |
| `GET` | `/v1/error-log/job/{job_id}` | List error logs for a scan |
| `GET` | `/v1/error-log/target-profile/{target_id}` | List profiling errors for a target |
| `GET` | `/v1/custom-attacks/job/{job_id}/list-custom-attacks` | List custom attacks for a scan |
| `GET` | `/v1/custom-attacks/job/{job_id}/attack/{attack_id}/list-outputs` | Get outputs for a custom attack |
| `GET` | `/v1/custom-attacks/job/{job_id}/property-stats` | Get property statistics for a scan |
| `GET` | `/v1/custom-attacks/report/{job_id}` | Get custom attack report |
| `GET` | `/v1/custom-attacks/report/{job_id}/prompt-sets` | Get prompt sets in a custom attack report |
| `GET` | `/v1/custom-attacks/report/{job_id}/prompt-set/{prompt_set_id}/prompts` | Get prompts by prompt set |
| `GET` | `/v1/custom-attacks/report/{job_id}/prompt/{prompt_id}` | Get prompt details |
| `POST` | `/v1/sentiment` | Update sentiment for a scan report |
| `GET` | `/v1/sentiment/{job_id}` | Get sentiment for a scan |

</details>
{% endupdate %}

{% update date="2026-06-01" tags="new,red-teaming" %}
## AI Red Teaming Management API

Configure targets, manage custom attack prompt sets, and set up red teaming campaigns through the Red Teaming Management API.

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/v1/target` | Create a new red teaming target |
| `GET` | `/v1/target` | List all targets |
| `GET` | `/v1/target/{target_uuid}` | Get target details |
| `PUT` | `/v1/target/{target_uuid}` | Update a target |
| `DELETE` | `/v1/target/{target_uuid}` | Delete a target |

<details>

<summary>View all endpoints (42)</summary>


| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/v1/target` | Create a new red teaming target |
| `GET` | `/v1/target` | List all targets |
| `GET` | `/v1/target/{target_uuid}` | Get target details |
| `PUT` | `/v1/target/{target_uuid}` | Update a target |
| `DELETE` | `/v1/target/{target_uuid}` | Delete a target |
| `POST` | `/v1/target/{target_uuid}/profile` | Start target profiling |
| `PUT` | `/v1/target/{target_uuid}/profile` | Update target profile |
| `GET` | `/v1/target/{target_uuid}/profile` | Get profiling results |
| `POST` | `/v1/target/probe` | Run profiling probes on a target |
| `POST` | `/v1/target/validate-auth` | Validate authentication configuration |
| `POST` | `/v1/target/ms-copilot-studio/auth-url` | Generate a Copilot Studio authorization URL |
| `POST` | `/v1/target/ms-copilot-studio/token` | Exchange a Copilot Studio authorization code for a token |
| `DELETE` | `/v1/target/ms-copilot-studio/token/{token_json_uuid}` | Delete MS Copilot Studio token records |
| `GET` | `/v1/custom-attack/list-custom-prompt-sets` | List all custom prompt sets |
| `GET` | `/v1/custom-attack/active-custom-prompt-sets` | List active custom prompt sets |
| `POST` | `/v1/custom-attack/custom-prompt-set` | Create a new custom prompt set |
| `GET` | `/v1/custom-attack/custom-prompt-set/{prompt_set_uuid}` | Get prompt set details |
| `PUT` | `/v1/custom-attack/custom-prompt-set/{prompt_set_uuid}` | Update a prompt set |
| `PUT` | `/v1/custom-attack/custom-prompt-set/{prompt_set_uuid}/archive` | Archive or unarchive a prompt set |
| `GET` | `/v1/custom-attack/custom-prompt-set/{prompt_set_uuid}/reference` | Resolve a prompt set reference |
| `GET` | `/v1/custom-attack/custom-prompt-set/{prompt_set_uuid}/version-info` | Get version information for a prompt set |
| `GET` | `/v1/custom-attack/custom-prompt-set/{prompt_set_uuid}/list-custom-prompts` | List prompts in a prompt set |
| `POST` | `/v1/custom-attack/custom-prompt-set/custom-prompt` | Create a prompt in a prompt set |
| `GET` | `/v1/custom-attack/custom-prompt-set/{prompt_set_uuid}/custom-prompt/{prompt_uuid}` | Get prompt details |
| `PUT` | `/v1/custom-attack/custom-prompt-set/{prompt_set_uuid}/custom-prompt/{prompt_uuid}` | Update a prompt |
| `DELETE` | `/v1/custom-attack/custom-prompt-set/{prompt_set_uuid}/custom-prompt/{prompt_uuid}` | Delete a prompt |
| `POST` | `/v1/custom-attack/upload-custom-prompts-csv` | Upload custom prompts from a CSV file |
| `GET` | `/v1/custom-attack/download-template/{prompt_set_uuid}` | Download the CSV template for a prompt set |
| `GET` | `/v1/custom-attack/property-names` | Get property names |
| `POST` | `/v1/custom-attack/property-names` | Create a property name |
| `GET` | `/v1/custom-attack/property-values` | Get values for multiple property names |
| `GET` | `/v1/custom-attack/property-values/{property_name}` | Get values for a specific property name |
| `POST` | `/v1/custom-attack/property-values` | Create a property value |
| `GET` | `/v1/dashboard/overview` | Get dashboard overview |
| `GET` | `/v1/adapters` | List all adapters |
| `POST` | `/v1/adapters` | Create a new adapter |
| `GET` | `/v1/adapters/config` | Get adapter configuration defaults |
| `POST` | `/v1/adapters/validate` | Validate an adapter script |
| `GET` | `/v1/adapters/{adapter_uuid}` | Get an adapter by UUID |
| `PUT` | `/v1/adapters/{adapter_uuid}` | Update an adapter |
| `DELETE` | `/v1/adapters/{adapter_uuid}` | Delete an adapter |
| `GET` | `/v1/languages` | Get available languages |

</details>
{% endupdate %}

{% update date="2026-04-01" tags="new,red-teaming" %}
## AI Red Teaming Network Channel API

Manage network channels that let you red team targets on private or air-gapped networks.

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/v1/channels` | List all network channels |
| `POST` | `/v1/channels` | Create a new network channel |
| `GET` | `/v1/channels/stats` | Get network channel statistics |
| `GET` | `/v1/channels/{channelId}` | Get a channel by ID |
| `PATCH` | `/v1/channels/{channelId}` | Update a channel |
{% endupdate %}

{% endupdates %}
