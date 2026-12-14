A lab project for the EduQual Level 6 Diploma in Artificial Intelligence & Operations, by Md Irfan Alam.

It collects metrics from a demo application, detects anomalies (Isolation Forest and robust z-score), forecasts trends (Holt-Winters), correlates incidents for root cause analysis, and runs a controlled, allow-listed recovery.

Container    Role
demo-app	  Instrumented FastAPI workload with fault injection
aiops-core	Incident API and analytics worker, with a SQLite store
remediator	Token-protected recovery actions, no Docker socket
prometheus	Metrics collection
grafana	    Dashboards
loki	      Log backend (no log shipper in this edition)
