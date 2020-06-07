## Introduction

This document describes the design for productionizing the parallel execution of WFS by partitions.

### Current Design

#### Deduplication Samza job:
- It pushes events to unique kafka topic using did as partition key.

#### Unique backup secor process:
- Output file pattern used - `output_file_pattern: "{partition}-{currentTimestamp}.json"`
- Adhoc analytics team is using unique backup data

### Enhancements required

#### 1. Deduplication Samza job:

- No changes required as it is already using did as partition key

#### 2. Unique backup secor process:

- Output file pattern should include kafka partition. Its a config change - `output_file_pattern: "{kafkaPartition}/{partition}-{currentTimestamp}.json"`

#### 3. Framework/WFS changes
- Azure Fetcher Framework changes to include partitions
- New script to take number partitions as parameter and trigger multiple WFS job.

#### 4. Handling data replay scenario
- Kafka dispatcher changes to include key

#### Transition steps
- Deployement of secor jobs to be done one day before Data products deployment as WFS always runs for previous day's data.

1. Steps for secor deployment - 
    - Stop Deduplication samza job
    - Wait for 0 lag in unique backup secor process and then stop the process
    - Deploy unique backup secor process with new changes
2. After next day's WFS execution, deploy data product changes.