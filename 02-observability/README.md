# 02 · Observability

> 🚧 Write-up in progress

Metrics with Prometheus, dashboards in Grafana, and centralized logs in Loki, covering the Proxmox host and every VM in the lab.

## Goal
<!-- What did you want to see or be alerted on? Host health, VM resources, service uptime, logs in one place. -->

## Design
<!-- Diagram: exporters → Prometheus → Grafana; log shipper → Loki → Grafana. Where each piece runs. -->

## Build

### Prometheus
<!-- Scrape targets: node_exporter on each VM, a Proxmox exporter for the host, anything else. Retention settings. -->

### Grafana
<!-- Data sources, the dashboards you built or imported (with IDs), how you access it. -->

### Loki
<!-- Which log shipper (Promtail or Grafana Alloy), which logs are collected, labels used. -->

### Alerting
<!-- Alertmanager or Grafana alerts? What triggers an alert and where it's sent. -->

## Results
<!-- Dashboard screenshots from ./screenshots/. -->

## Lessons learned
<!-- What broke, what you'd do differently. -->

## Configs
<!-- prometheus.yml, docker-compose.yml, dashboard JSON exports, Loki config. Sanitize hostnames and IPs. -->
