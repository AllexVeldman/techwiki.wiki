# Prometheus
## Query for in-use deprecated APIs
If prometheus scrapes the k8s metrics (https://kubernetes.io/docs/reference/instrumentation/metrics/):

`apiserver_requested_deprecated_apis`

## Slow rule evaluations
When `PrometheusMissingRuleEvaluations` alert hits, find the offending rule(s) with:

`prometheus_rule_group_last_duration_seconds > 1`