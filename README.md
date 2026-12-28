# SLO and Error Budget Tracker for Splunk

**Download:** [slo_error_budget_tracker_for_splunk-1.0.0.tgz](https://github.com/zmour/slo_error_budget_tracker_for_splunk/releases/latest)

![Overview, with demo data](.github/overview.png)

Service level objectives and error budgets from the web logs you already have in the Splunk platform: availability, client errors, latency, burn rate and alerts. No Observability Cloud needed.

- Version: 1.0.0
- Author: Ali Zemour (ali.zemour@gmail.com)
- Needs: the CIM data model Web, with status and response_time
- The 3D chart needs Splunk Cloud Platform 10.1.2507 or Splunk Enterprise 10.2, or later

## Install

Install it on a search head. Create an objective on the Define page. The first counts come within an hour.

## What it writes

Objectives, hourly counts for 35 days and history, in the KV store of the app.

## Limits

- The smallest step is one hour.
- response_time must be in milliseconds.
- A subsearch reads at most 50 000 rows: with many sites and exact times, accelerate the data model and narrow the site.

## Third-party content

three.js (MIT), see LICENSES/three.txt

## License

Apache-2.0. Bundled libraries keep their own license.

## Screenshots

The values are samples.

![Overview](.github/screenshots/1_overview.png)

![Define](.github/screenshots/2_define.png)

![Detail](.github/screenshots/3_detail.png)

![Guide](.github/screenshots/4_guide.png)
