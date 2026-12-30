# Splunk-SPL-Log-Analysis-SOC-Investigation
Hands-on Splunk SIEM project covering SPL commands, SSH authentication log analysis, brute-force detection, security event investigation and SOC monitoring.

# SPLUNK – Search Processing Language (SPL)
# 1. Project Overview

Splunk is a platform used to collect, index, search, monitor and analyse machine-generated data such as operating-system events, application logs, firewall records and authentication activity.

Security Operations Center (SOC) analysts use Splunk as a SIEM or log-analysis platform to investigate suspicious behaviour, identify patterns and support incident response.

This project focuses on practical use of Search Processing Language (SPL). You will ingest or search security logs, filter events, extract useful fields, summarise activity, identify repeated failed logins, view trends over time and prepare evidence that can be used in a SOC investigation.

### 1.1 Problem Statement

Security logs can contain thousands of events. Manually reviewing every event is slow and makes it difficult to identify repeated login failures or unusual source IP addresses.

This project uses SPL to turn raw log data into useful investigation results.

### 1.2 Expected Outcome

- Search and filter SSH or Windows authentication events.
- Count login attempts and group them by user or source IP.
- Identify the most active source IPs and targeted accounts.
- Visualise authentication activity over time.
- Create a simple investigation summary with screenshots and SPL queries.

---

# 2. Objectives and Scope

### 2.1 Objectives

- Understand what SPL is and how a search pipeline works.
- Learn search, stats, table, dedup, top and timechart.
- Learn field selection, filtering, sorting, renaming and calculated fields.
- Analyse SSH authentication logs for failed and successful login activity.
- Recognise patterns that may indicate password guessing or brute-force attempts.
- Document the process in a repeatable, evidence-based format.

### 2.2 Scope and Safety

Perform this project only on systems and log data that you own or are authorised to analyse.

Use a local lab, sample logs or approved organisational data.

A high number of failed logins is a detection lead, not proof of a successful compromise. Validate findings with surrounding events and asset/user context.

### 2.3 Out of Scope

- Attempting to access accounts or systems without permission.
- Treating a single failed login as proof of an attack.
- Assuming every log source uses the same field names or sourcetype.

---

# 3. Lab Architecture and Requirements

A simple lab can use a Linux machine that generates authentication logs and a Splunk instance that receives or monitors those logs.

For a first exercise, you may also use Splunk's sample data or an existing lab index.

| Component | Purpose / Example |
|---|---|
| Splunk | Search, index and analyse events. |
| Log source | Linux VM, Windows host, firewall or sample dataset. |
| Data input | Upload, monitor a file, or receive logs through a configured forwarder. |
| Index | Logical storage location, e.g. main or a custom security index. |
| Sourcetype | Describes the format/source of events, e.g. linux_secure (if configured). |
| Search & Reporting | Splunk app used to run SPL searches and view results. |

### 3.1 Example Data Flow

```text
Linux / Windows / Network Device
              |
              v
       Input or Forwarder
              |
              v
        Splunk Indexer
              |
              v
             Index
              |
              v
          SPL Search
              |
              v
 Investigation / Dashboard / Alert
```

<img width="1000" height="646" alt="image" src="https://github.com/user-attachments/assets/86608653-a29c-4dc2-b736-d81c0e64f2ef" />

---

# 4. Data Ingestion and Validation

### 4.1 Ingest or Select Data

Use one of the following methods according to your lab setup:

1. Add a file or directory as a monitored input.
2. Configure a Universal Forwarder.
3. Use an approved sample dataset.

The exact menu names vary by Splunk version and deployment.

Steps:

1. Open **Settings → Add Data** (or the equivalent data-input page).
2. Choose the relevant input method and select the authorised log file or source.
3. Set the destination index and sourcetype. Use a clear, consistent name.
4. Complete the input setup and wait for events to be indexed.
5. Open Search & Reporting and verify that events are searchable.

<img width="1000" height="517" alt="image" src="https://github.com/user-attachments/assets/b7997819-6e77-4651-bb61-e9b01138bd80" />
<img width="1000" height="509" alt="image" src="https://github.com/user-attachments/assets/4b079345-d178-480d-82f6-1a1638b32055" />


### 4.2 Validate the Dataset

Start broad, then narrow your search. Replace the example index and sourcetype with values that exist in your Splunk environment.

**Example 1 – Search failed SSH login events**

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed SSH Login" | head 20
```

**Example 2 – Count events by sourcetype**

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed SSH Login" | stats count by sourcetype
```

**Example 3 – Discover available fields**

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed SSH Login" | fieldsummary
```

### 4.3 Example Linux SSH Events

A Linux authentication log may contain messages similar to these. Actual wording and field extraction vary by Linux distribution and logging configuration.

```text
Failed password for invalid user test from 192.0.2.25 port 51522 ssh2
Failed password for mahesh from 192.0.2.25 port 51524 ssh2
Accepted password for mahesh from 192.0.2.30 port 51530 ssh2
```

**Documentation note:** 192.0.2.0/24 is reserved for examples. Replace it with lab data in your screenshots.

The field names user, src_ip and action may not exist automatically; they must be extracted or mapped from your events.

---

# 5. SPL Syntax and Search Workflow

### 5.1 What is SPL?

SPL stands for Search Processing Language. It is Splunk's search language for finding, filtering, transforming and analysing event data.

- The first part of a search selects events, often by index, sourcetype, time or keywords.
- The pipe character `|` sends the results to the next command.
- Commands after the pipe transform, summarise, format or visualise the results.

**Example SPL query**

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed SSH Login" | stats count by id.orig_h, username
```

### 5.2 Search Pipeline

Read the query from left to right:

**Retrieve matching events → Filter or transform them → Produce a result**
<img width="1000" height="508" alt="image" src="https://github.com/user-attachments/assets/debda445-7c82-4cce-abca-530d797c2b98" />


### 5.3 Important Search Concepts

| Concept | Meaning |
|---|---|
| index | The Splunk index where events are stored. |
| sourcetype | The format/category assigned to incoming events. |
| host | The host value associated with an event. |
| source | The input source, such as a file path. |
| _time | The event timestamp used for time-based searches. |
| field | A name/value extracted from an event. |
| pipe \| | Passes results from one SPL command to the next. |
| time range | Limits the events searched by event time. |

**Tip:** Use the fields sidebar or fieldsummary to verify field names. Field names are case-sensitive in many SPL contexts, so copy the exact name shown by Splunk.

---

# 6. Core SPL Commands

### 6.1 search — Find and Filter Events

The search command is used to retrieve events matching terms and field-value conditions. It is commonly the starting point of a SOC investigation.

**Base search – Identify available SSH log sources**

```spl
index=* source="*ssh_log_new*" | stats count by index sourcetype source
```

**Example 1 – Search all SSH log events**

```spl
index=YOUR_INDEX source="*ssh_log_new*"
```

**Example 2 – Search failed SSH login attempts**

```spl
index=YOUR_INDEX source="*ssh_log_new*" "Failed password"
```

**Example 3 – Search successful SSH logins**

```spl
index=YOUR_INDEX source="*ssh_log_new*" "Accepted password"
```

**SOC use:** Begin an incident investigation by narrowing events to a source, host, user, time or suspicious message.
<img width="1000" height="509" alt="image" src="https://github.com/user-attachments/assets/cebeb89c-9d4c-4067-b68e-9bfb0b111a1f" />


### 6.2 stats — Summarise Events

stats calculates aggregate values such as count, sum, average, minimum and maximum. It is especially useful for grouping events by user, host or SSH.

**Example 1 – Total matching SSH events**

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" | stats count
```

**Example 2 – Event count by user (only if user exists)**

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" | stats count by user
```

**Example 3 – Failed SSH login events by source**

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed password" | stats count by id.orig_h
```

**Example 4 – Failed attempts by source and targeted account**

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed password" | stats count by id.orig_h | sort - count
```

**SOC use:** Identify repeated authentication failures and prioritise the most active sources. A high count is a signal to investigate, not a final verdict.

<img width="1000" height="507" alt="image" src="https://github.com/user-attachments/assets/a2177bc9-2ccc-472b-8b1c-c1631282ffc1" />


### 6.3 table — Display Selected Fields

table displays selected fields in a clean tabular format. It is useful for evidence and reports.

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json"
| table _time host user src_ip action
```

Use only fields that exist in your data. If action or src_ip is missing, remove it or extract it first.

**SOC use:** Create a readable event timeline or exportable evidence view.

<img width="1000" height="512" alt="image" src="https://github.com/user-attachments/assets/05a32a3d-6c71-4c45-8b66-ca09ec33a96a" />

### 6.4 dedup — Remove Duplicate Results

dedup keeps one result for each unique combination of the specified field values. It does not delete source events from the index.

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json"
| dedup user
| table user
```

**Example – Count unique source IPs**

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json"
| stats dc(src_ip) AS unique_source_ips
```

Important: dedup returns one representative event per value; it is not a substitute for stats when you need counts. Use stats dc(src_ip) for a distinct count.

**SOC use:** Quickly list unique source IPs or accounts seen in a dataset.
<img width="1000" height="506" alt="image" src="https://github.com/user-attachments/assets/9f97cfa3-19dc-4bc0-ac54-151fd04249cd" />


### 6.5 top — Most Frequent Values

top displays the most frequent values of a field and includes counts and percentages.

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed SSH Login" | top id.orig_h
```

**SOC use:** Identify the most active source IPs or most frequently targeted accounts. Validate whether the activity is expected (for example, a misconfigured service or a user mistyping a password).

<img width="1000" height="509" alt="image" src="https://github.com/user-attachments/assets/ee27817f-0d8c-4e83-b794-837641ee43c5" />


### 6.6 timechart — Activity Over Time

timechart creates a time-series result that Splunk can display as a chart. It helps analysts identify spikes and changes in activity.

**Example 1 – All SSH activity over time**

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json"
| timechart count
```

**Example 2 – Failed SSH login activity per minute**

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json"
event_type="Failed SSH Login" | timechart span=1m count
```

**Example 3 – Identify the top source IPs**

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed password" | top limit=5 src_ip | fields src_ip | format
```

For a straightforward multi-series chart, use a bounded set of known IPs or a field split:

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed password" | timechart span=5m count BY src_ip limit=5
```

**SOC use:** Spot bursts of failed authentication and check whether activity is continuing.

<img width="1000" height="509" alt="image" src="https://github.com/user-attachments/assets/2b98f185-8fe4-4e38-86db-2be7ebcf856b" />


---

# 7. Additional SPL Commands Every SOC Analyst Should Know

### 7.1 fields — Include or Remove Fields

Use fields to keep only useful fields or remove noisy ones.

**Example 1 – Include selected fields**

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed SSH Login" | fields _time host user src_ip
```

**Example 2 – Exclude unnecessary fields**

```spl
index=<ssh_index> | fields - _raw _bkt _cd
```

### 7.2 sort — Order Results

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed SSH Login" | stats count by src_ip | sort - count
```

A minus sign sorts in descending order. Use sort count for ascending order.

### 7.3 head and tail — First or Last Results

**Example 1 – First 20 results after sorting newest first**

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed SSH Login" | sort - _time | head 20
```

**Example 2 – First 20 results after sorting oldest first**

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed SSH Login" | sort _time | head 20
```

Use a clear time range and sort direction so the output has the intended meaning.

### 7.4 where — Filter Calculated Results

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed SSH Login" | stats count by user | where count >= 5
```

where is useful after aggregation. For basic event filtering, use search before the pipe.

### 7.5 eval — Create or Calculate Fields

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed SSH Login" | eval event_category=if(match(_raw,"Failed SSH Login"),"Failed Login","Other") | stats count by event_category
```

eval can create calculated fields. The expression above classifies events based on the raw event text; adapt it to the actual log format.

### 7.6 rename — Rename a Field

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" | stats count by src_ip | rename src_ip AS "Source IP", count AS "Failed Attempts"
```

### 7.7 rex — Extract Fields with a Regular Expression

rex extracts a field from raw event text when automatic field extraction is unavailable.

This example extracts an IPv4 address after the word 'from' in a typical SSH message.

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed SSH Login" | rex "from (?<src_ip>\d{1,3}(?:\.\d{1,3}){3})" | stats count by src_ip
```

Regular expressions should be tested against your real log format. This simple pattern extracts an address-shaped string; it does not validate whether the address is a valid routable IP.

### 7.8 bin — Group Numeric or Time Values into Buckets

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed SSH Login" | bin _time span=5m | stats count by _time
```

### 7.9 eventstats — Add Aggregate Context to Each Event

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed SSH Login" | eventstats count AS total_failed_events by src_ip | table _time user src_ip total_failed_events
```

### 7.10 transaction — Correlate Related Events (Use Carefully)

transaction can group related events using shared fields and time constraints, but it may be resource-intensive on large datasets.

Prefer stats, streamstats or other efficient approaches when they meet the requirement.

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" | transaction user maxspan=5m
```

### 7.11 iplocation — Enrich IP Addresses

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed SSH Login" | iplocation src_ip | stats count by Country
```

IP geolocation is approximate and may be unavailable for private, reserved or unrecognised addresses. Do not treat location alone as proof of malicious activity.

### 7.12 lookup — Add Context from a Lookup Table

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" | lookup asset_inventory ip AS src_ip OUTPUT asset_owner asset_type
```

This example assumes you have created a lookup named asset_inventory with matching columns. Lookups can add approved asset or business context to events.

### 7.13 appendpipe / append — Combine Results

These commands can combine or further process result sets. Learn them after becoming comfortable with the core search pipeline; use them only when the output requirement is clear.

---

# 8. Practical Investigation: SSH Brute-Force Detection

**Scenario:** A SOC analyst receives an alert or user report about repeated SSH authentication failures.

The analyst needs to determine:

- Which source IPs are involved.
- Which accounts are targeted.
- Whether any login succeeded.
- When the activity occurred.

### 8.1 Step 1 — Define the Time Window and Search

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed SSH Login"
```

Set the time picker to a defined period, such as the last 24 hours, or the time window supplied by the alert.

Record the exact period in your report.

### 8.2 Step 2 — Count Failed Attempts

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed SSH Login" | stats count AS failed_attempts
```

### 8.3 Step 3 — Identify the Top Source IPs

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed SSH Login" | rex "from (?<src_ip>\d{1,3}(?:\.\d{1,3}){3})" | top limit=10 src_ip
```

### 8.4 Step 4 — Identify Targeted Accounts

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed SSH Login" | rex "for (?:invalid user )?(?<user>\S+) from" | stats count by user | sort - count
```

This extraction is based on a common OpenSSH message format. Check the extracted values against raw events before relying on them.

### 8.5 Step 5 — Check for Successful SSH Logins

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="successful SSH Login"
```

Compare source IPs and usernames from successful events with the failed-attempt results.

A successful login after repeated failures deserves investigation, but confirm the account owner, source, time and expected activity.

### 8.6 Step 6 — Build a Timeline

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed SSH Login" | timechart span=5m count
```

### 8.7 Step 7 — Review Event Details

```spl
source="ssh_logs_new.json" host="LAPTOP-LJODC8GG" sourcetype="_json" event_type="Failed SSH Login" | table _time host user src_ip _raw
```

Review raw events and nearby events.

Check whether the source is an approved scanner, VPN, jump host, monitoring system or an unknown external address.

Correlate with firewall, VPN, endpoint and identity logs where available.


### 8.8 Step 8 — Record the Investigation

| Investigation Field | What to Record |
|---|---|
| Case / ticket ID | Use your lab case ID, e.g. LAB-SPL-001. |
| Time window | Exact start and end time, including timezone. |
| Data source | Index, sourcetype, host and log source. |
| Observed activity | Failed attempts, targeted users, source IPs and timeline. |
| Successful authentication | Whether related accepted-login events were found. |
| Validation | Raw event review and relevant contextual checks. |
| Assessment | Suspicious / benign / inconclusive, with reasoning. |
| Recommended action | Escalate, monitor, verify with owner, or tune detection. |

---

# 9. Troubleshooting and Common Mistakes

| Problem | Possible Reason | What to Check |
|---|---|---|
| No results | Wrong index, sourcetype or time range. | Confirm index, time picker and event ingestion. |
| Unknown index | Index name does not exist or user lacks permission. | Use a valid index or ask the Splunk admin. |
| Field is blank | Field extraction is missing or name differs. | Inspect raw event; use fieldsummary or rex. |
| Search is slow | Broad time range or high-volume data. | Narrow time, add index/sourcetype filters, use efficient commands. |
| timechart is empty | No valid _time values or no matching events. | Check timestamps and the time picker. |
| Wrong counts | Duplicates, wrong filters or different event formats. | Review raw events and search conditions. |
| Unexpected source IP | NAT, proxy, VPN or parsing differences. | Correlate with network and identity logs. |

### 9.1 Common SPL Mistakes

- Using index=ssh when no index named ssh exists.
- Assuming src_ip, user or action fields exist without checking extraction.
- Using dedup when the goal is to count events; use stats count instead.
- Using a broad search without setting a suitable time range.
- Treating a high number of failures as confirmed compromise.
- Forgetting that timechart uses event time and depends on valid timestamps.

---

# 10. Conclusion

### 10.1 Conclusion

In this project, Splunk SPL was used to search and analyse authentication logs.

The core commands search, stats, table, dedup, top and timechart support common SOC tasks such as filtering events, counting activity, identifying frequent source IPs and visualising trends.

Additional commands such as fields, sort, where, eval and rex make searches more flexible.

The investigation workflow demonstrates how an analyst can move from raw logs to evidence-based findings.

The final assessment must always be based on validated events and environmental context.

### 10.2 Skills Demonstrated

- SIEM navigation and log-source validation.
- SPL search construction and field discovery.
- Authentication log analysis and basic threat hunting.
- Brute-force detection logic and timeline analysis.
- Evidence capture, documentation and SOC-style reporting.

---

# Appendix A: SPL Quick Reference

| Command | Purpose | Example |
|---|---|---|
| search | Find/filter events | `index=<index> "Failed password"` |
| stats | Aggregate results | ` stats count by user` |
| table | Choose displayed fields | ` table _time user src_ip` |
| dedup | Keep one result per value | ` dedup src_ip` |
| top | Most frequent values | ` top src_ip` |
| timechart | Time-based chart | ` timechart span=5m count` |
| fields | Include/exclude fields | ` fields _time host user` |
| sort | Sort results | ` sort - count` |
| head | Return first N results | ` head 20` |
| where | Filter using expressions | ` where count >= 5` |
| eval | Create calculated fields | ` eval status="review"` |
| rename | Rename fields | ` rename src_ip AS "Source IP"` |
| rex | Extract fields with regex | ` rex "from (?<src_ip>\\S+)"` |
| bin | Bucket values/time | ` bin _time span=5m` |
| eventstats | Add aggregate values to events | ` eventstats count by src_ip` |
| iplocation | Add approximate IP geography | ` iplocation src_ip` |
| lookup | Enrich with lookup data | ` lookup asset_inventory ip OUTPUT owner` |

---
