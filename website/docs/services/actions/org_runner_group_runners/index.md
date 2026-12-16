--- 
title: org_runner_group_runners
hide_title: false
hide_table_of_contents: false
keywords:
  - org_runner_group_runners
  - actions
  - github
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the org_runner_group_runners resource in the github actions service using SQL"
custom_edit_url: null
image: /img/stackql-github-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>org_runner_group_runners</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="org_runner_group_runners" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="github.actions.org_runner_group_runners" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="list_self_hosted_runners_in_group_for_org"
    values={[
        { label: 'list_self_hosted_runners_in_group_for_org', value: 'list_self_hosted_runners_in_group_for_org' }
    ]}
>
<TabItem value="list_self_hosted_runners_in_group_for_org">

Response

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><CopyableCode code="id" /></td>
    <td><code>integer</code></td>
    <td>The ID of the runner.</td>
</tr>
<tr>
    <td><CopyableCode code="name" /></td>
    <td><code>string</code></td>
    <td>The name of the runner. (example: iMac)</td>
</tr>
<tr>
    <td><CopyableCode code="runner_group_id" /></td>
    <td><code>integer</code></td>
    <td>The ID of the runner group.</td>
</tr>
<tr>
    <td><CopyableCode code="busy" /></td>
    <td><code>boolean</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="ephemeral" /></td>
    <td><code>boolean</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="labels" /></td>
    <td><code>array</code></td>
    <td></td>
</tr>
<tr>
    <td><CopyableCode code="os" /></td>
    <td><code>string</code></td>
    <td>The Operating System of the runner. (example: macos)</td>
</tr>
<tr>
    <td><CopyableCode code="status" /></td>
    <td><code>string</code></td>
    <td>The status of the runner. (example: online)</td>
</tr>
<tr>
    <td><CopyableCode code="version" /></td>
    <td><code>string</code></td>
    <td>The version of the GitHub Actions Runner software. This is only set if the runner has connected to the service at least once. (example: 2.323.0)</td>
</tr>
</tbody>
</table>
</TabItem>
</Tabs>

## Methods

The following methods are available for this resource:

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Accessible by</th>
    <th>Required Params</th>
    <th>Optional Params</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr>
    <td><a href="#list_self_hosted_runners_in_group_for_org"><CopyableCode code="list_self_hosted_runners_in_group_for_org" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-org"><code>org</code></a>, <a href="#parameter-runner_group_id"><code>runner_group_id</code></a></td>
    <td><a href="#parameter-per_page"><code>per_page</code></a>, <a href="#parameter-page"><code>page</code></a></td>
    <td>Lists self-hosted runners that are in a specific organization group.<br /><br />OAuth app tokens and personal access tokens (classic) need the `admin:org` scope to use this endpoint.</td>
</tr>
<tr>
    <td><a href="#add_self_hosted_runner_to_group_for_org"><CopyableCode code="add_self_hosted_runner_to_group_for_org" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-org"><code>org</code></a>, <a href="#parameter-runner_group_id"><code>runner_group_id</code></a>, <a href="#parameter-runner_id"><code>runner_id</code></a></td>
    <td></td>
    <td>Adds a self-hosted runner to a runner group configured in an organization.<br /><br />OAuth tokens and personal access tokens (classic) need the `admin:org` scope to use this endpoint.</td>
</tr>
<tr>
    <td><a href="#set_self_hosted_runners_in_group_for_org"><CopyableCode code="set_self_hosted_runners_in_group_for_org" /></a></td>
    <td><CopyableCode code="replace" /></td>
    <td><a href="#parameter-org"><code>org</code></a>, <a href="#parameter-runner_group_id"><code>runner_group_id</code></a>, <a href="#parameter-runners"><code>runners</code></a></td>
    <td></td>
    <td>Replaces the list of self-hosted runners that are part of an organization runner group.<br /><br />OAuth app tokens and personal access tokens (classic) need the `admin:org` scope to use this endpoint.</td>
</tr>
<tr>
    <td><a href="#remove_self_hosted_runner_from_group_for_org"><CopyableCode code="remove_self_hosted_runner_from_group_for_org" /></a></td>
    <td><CopyableCode code="delete" /></td>
    <td><a href="#parameter-org"><code>org</code></a>, <a href="#parameter-runner_group_id"><code>runner_group_id</code></a>, <a href="#parameter-runner_id"><code>runner_id</code></a></td>
    <td></td>
    <td>Removes a self-hosted runner from a group configured in an organization. The runner is then returned to the default group.<br /><br />OAuth app tokens and personal access tokens (classic) need the `admin:org` scope to use this endpoint.</td>
</tr>
</tbody>
</table>

## Parameters

Parameters can be passed in the `WHERE` clause of a query. Check the [Methods](#methods) section to see which parameters are required or optional for each operation.

<table>
<thead>
    <tr>
    <th>Name</th>
    <th>Datatype</th>
    <th>Description</th>
    </tr>
</thead>
<tbody>
<tr id="parameter-org">
    <td><CopyableCode code="org" /></td>
    <td><code>string</code></td>
    <td>The organization name. The name is not case sensitive.</td>
</tr>
<tr id="parameter-runner_group_id">
    <td><CopyableCode code="runner_group_id" /></td>
    <td><code>integer</code></td>
    <td>Unique identifier of the self-hosted runner group.</td>
</tr>
<tr id="parameter-runner_id">
    <td><CopyableCode code="runner_id" /></td>
    <td><code>integer</code></td>
    <td>Unique identifier of the self-hosted runner.</td>
</tr>
<tr id="parameter-page">
    <td><CopyableCode code="page" /></td>
    <td><code>integer</code></td>
    <td>The page number of the results to fetch. For more information, see "[Using pagination in the REST API](https://docs.github.com/rest/using-the-rest-api/using-pagination-in-the-rest-api)."</td>
</tr>
<tr id="parameter-per_page">
    <td><CopyableCode code="per_page" /></td>
    <td><code>integer</code></td>
    <td>The number of results per page (max 100). For more information, see "[Using pagination in the REST API](https://docs.github.com/rest/using-the-rest-api/using-pagination-in-the-rest-api)."</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="list_self_hosted_runners_in_group_for_org"
    values={[
        { label: 'list_self_hosted_runners_in_group_for_org', value: 'list_self_hosted_runners_in_group_for_org' }
    ]}
>
<TabItem value="list_self_hosted_runners_in_group_for_org">

Lists self-hosted runners that are in a specific organization group.<br /><br />OAuth app tokens and personal access tokens (classic) need the `admin:org` scope to use this endpoint.

```sql
SELECT
id,
name,
runner_group_id,
busy,
ephemeral,
labels,
os,
status,
version
FROM github.actions.org_runner_group_runners
WHERE org = '{{ org }}' -- required
AND runner_group_id = '{{ runner_group_id }}' -- required
AND per_page = '{{ per_page }}'
AND page = '{{ page }}'
;
```
</TabItem>
</Tabs>


## `REPLACE` examples

<Tabs
    defaultValue="add_self_hosted_runner_to_group_for_org"
    values={[
        { label: 'add_self_hosted_runner_to_group_for_org', value: 'add_self_hosted_runner_to_group_for_org' },
        { label: 'set_self_hosted_runners_in_group_for_org', value: 'set_self_hosted_runners_in_group_for_org' }
    ]}
>
<TabItem value="add_self_hosted_runner_to_group_for_org">

Adds a self-hosted runner to a runner group configured in an organization.<br /><br />OAuth tokens and personal access tokens (classic) need the `admin:org` scope to use this endpoint.

```sql
REPLACE github.actions.org_runner_group_runners
SET 
-- No updatable properties
WHERE 
org = '{{ org }}' --required
AND runner_group_id = '{{ runner_group_id }}' --required
AND runner_id = '{{ runner_id }}' --required;
```
</TabItem>
<TabItem value="set_self_hosted_runners_in_group_for_org">

Replaces the list of self-hosted runners that are part of an organization runner group.<br /><br />OAuth app tokens and personal access tokens (classic) need the `admin:org` scope to use this endpoint.

```sql
REPLACE github.actions.org_runner_group_runners
SET 
runners = '{{ runners }}'
WHERE 
org = '{{ org }}' --required
AND runner_group_id = '{{ runner_group_id }}' --required
AND runners = '{{ runners }}' --required;
```
</TabItem>
</Tabs>


## `DELETE` examples

<Tabs
    defaultValue="remove_self_hosted_runner_from_group_for_org"
    values={[
        { label: 'remove_self_hosted_runner_from_group_for_org', value: 'remove_self_hosted_runner_from_group_for_org' }
    ]}
>
<TabItem value="remove_self_hosted_runner_from_group_for_org">

Removes a self-hosted runner from a group configured in an organization. The runner is then returned to the default group.<br /><br />OAuth app tokens and personal access tokens (classic) need the `admin:org` scope to use this endpoint.

```sql
DELETE FROM github.actions.org_runner_group_runners
WHERE org = '{{ org }}' --required
AND runner_group_id = '{{ runner_group_id }}' --required
AND runner_id = '{{ runner_id }}' --required
;
```
</TabItem>
</Tabs>
