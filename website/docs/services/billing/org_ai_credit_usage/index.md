--- 
title: org_ai_credit_usage
hide_title: false
hide_table_of_contents: false
keywords:
  - org_ai_credit_usage
  - billing
  - github
  - infrastructure-as-code
  - configuration-as-data
  - cloud inventory
description: "Query, deploy and manage the org_ai_credit_usage resource in the github billing service using SQL"
custom_edit_url: null
image: /img/stackql-github-provider-featured-image.png
---

import CopyableCode from '@site/src/components/CopyableCode/CopyableCode';
import CodeBlock from '@theme/CodeBlock';
import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

Creates, updates, deletes, gets or lists an <code>org_ai_credit_usage</code> resource.

## Overview
<table><tbody>
<tr><td><b>Name</b></td><td><CopyableCode code="org_ai_credit_usage" /></td></tr>
<tr><td><b>Type</b></td><td>Resource</td></tr>
<tr><td><b>Id</b></td><td><CopyableCode code="github.billing.org_ai_credit_usage" /></td></tr>
</tbody></table>

## Fields

The following fields are returned by `SELECT` queries:

<Tabs
    defaultValue="get_github_billing_ai_credit_usage_report_org"
    values={[
        { label: 'get_github_billing_ai_credit_usage_report_org', value: 'get_github_billing_ai_credit_usage_report_org' }
    ]}
>
<TabItem value="get_github_billing_ai_credit_usage_report_org">

Response when getting a billing AI credit usage report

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
    <td><CopyableCode code="discountAmount" /></td>
    <td><code>number</code></td>
    <td>Discount amount of the usage line item.</td>
</tr>
<tr>
    <td><CopyableCode code="discountQuantity" /></td>
    <td><code>number</code></td>
    <td>Discount quantity of the usage line item.</td>
</tr>
<tr>
    <td><CopyableCode code="grossAmount" /></td>
    <td><code>number</code></td>
    <td>Gross amount of the usage line item.</td>
</tr>
<tr>
    <td><CopyableCode code="grossQuantity" /></td>
    <td><code>number</code></td>
    <td>Gross quantity of the usage line item.</td>
</tr>
<tr>
    <td><CopyableCode code="model" /></td>
    <td><code>string</code></td>
    <td>Model name.</td>
</tr>
<tr>
    <td><CopyableCode code="netAmount" /></td>
    <td><code>number</code></td>
    <td>Net amount of the usage line item.</td>
</tr>
<tr>
    <td><CopyableCode code="netQuantity" /></td>
    <td><code>number</code></td>
    <td>Net quantity of the usage line item.</td>
</tr>
<tr>
    <td><CopyableCode code="pricePerUnit" /></td>
    <td><code>number</code></td>
    <td>Price per unit of the usage line item.</td>
</tr>
<tr>
    <td><CopyableCode code="product" /></td>
    <td><code>string</code></td>
    <td>Product name.</td>
</tr>
<tr>
    <td><CopyableCode code="sku" /></td>
    <td><code>string</code></td>
    <td>SKU name.</td>
</tr>
<tr>
    <td><CopyableCode code="unitType" /></td>
    <td><code>string</code></td>
    <td>Unit type of the usage line item.</td>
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
    <td><a href="#get_github_billing_ai_credit_usage_report_org"><CopyableCode code="get_github_billing_ai_credit_usage_report_org" /></a></td>
    <td><CopyableCode code="select" /></td>
    <td><a href="#parameter-org"><code>org</code></a></td>
    <td><a href="#parameter-year"><code>year</code></a>, <a href="#parameter-month"><code>month</code></a>, <a href="#parameter-day"><code>day</code></a>, <a href="#parameter-user"><code>user</code></a>, <a href="#parameter-model"><code>model</code></a>, <a href="#parameter-product"><code>product</code></a></td>
    <td>Gets a report of AI credit usage for an organization. To use this endpoint, you must be an administrator of an organization within an enterprise or an organization account.<br /><br />**Note:** Only data from the past 24 months is accessible via this endpoint.</td>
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
<tr id="parameter-day">
    <td><CopyableCode code="day" /></td>
    <td><code>integer</code></td>
    <td>If specified, only return results for a single day. The value of `day` is an integer between `1` and `31`. If no `year` or `month` is specified, the default `year` and `month` are used.</td>
</tr>
<tr id="parameter-model">
    <td><CopyableCode code="model" /></td>
    <td><code>string</code></td>
    <td>The model name to query usage for. The name is not case sensitive.</td>
</tr>
<tr id="parameter-month">
    <td><CopyableCode code="month" /></td>
    <td><code>integer</code></td>
    <td>If specified, only return results for a single month. The value of `month` is an integer between `1` and `12`. Default value is the current month. If no year is specified the default `year` is used.</td>
</tr>
<tr id="parameter-product">
    <td><CopyableCode code="product" /></td>
    <td><code>string</code></td>
    <td>The product name to query usage for. The name is not case sensitive.</td>
</tr>
<tr id="parameter-user">
    <td><CopyableCode code="user" /></td>
    <td><code>string</code></td>
    <td>The user name to query usage for. The name is not case sensitive.</td>
</tr>
<tr id="parameter-year">
    <td><CopyableCode code="year" /></td>
    <td><code>integer</code></td>
    <td>If specified, only return results for a single year. The value of `year` is an integer with four digits representing a year. For example, `2025`. Default value is the current year.</td>
</tr>
</tbody>
</table>

## `SELECT` examples

<Tabs
    defaultValue="get_github_billing_ai_credit_usage_report_org"
    values={[
        { label: 'get_github_billing_ai_credit_usage_report_org', value: 'get_github_billing_ai_credit_usage_report_org' }
    ]}
>
<TabItem value="get_github_billing_ai_credit_usage_report_org">

Gets a report of AI credit usage for an organization. To use this endpoint, you must be an administrator of an organization within an enterprise or an organization account.<br /><br />**Note:** Only data from the past 24 months is accessible via this endpoint.

```sql
SELECT
discountAmount,
discountQuantity,
grossAmount,
grossQuantity,
model,
netAmount,
netQuantity,
pricePerUnit,
product,
sku,
unitType
FROM github.billing.org_ai_credit_usage
WHERE org = '{{ org }}' -- required
AND year = '{{ year }}'
AND month = '{{ month }}'
AND day = '{{ day }}'
AND user = '{{ user }}'
AND model = '{{ model }}'
AND product = '{{ product }}'
;
```
</TabItem>
</Tabs>
