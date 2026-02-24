# Data Dictionary - School Connectivity Dataset

| Column             | Description                          | Type   | Validation                       |
|-------------------|--------------------------------------|--------|----------------------------------|
| school_id          | Unique ID for each school            | int    | > 0                              |
| country            | Country where the school is located | string | Nigeria / Kenya / Ghana / Rwanda |
| students           | Number of students in the school    | int    | 50 – 1200                        |
| connectivity_type  | Type of internet connection         | string | Fiber / 4G / Satellite / Unknown |
| uptime_percent     | Percentage of network uptime        | float  | 0 – 100                          |
| avg_bandwidth_mbps | Average bandwidth in Mbps           | float  | > 0                              |