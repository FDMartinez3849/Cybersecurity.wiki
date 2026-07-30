# 1. Context Pillars (Mapped from Left-Hand Icons)
# Defines specific User Groups, Device Posture (e.g., CrowdStrike integration), and Location rules.

resource "cloudflare_zero_trust_access_group" "employees" {
  name       = "Full-Time Employees"
  account_id = var.account_id
  include = [{
    email = ["*@school.edu"]
  }]
}

# Represents Device Posture (e.g., requires CrowdStrike Falcon running)
resource "cloudflare_zero_trust_device_posture_integration" "crowdstrike_posture" {
  name       = "CrowdStrike ZTA Integration"
  type       = "crowdstrike"
  account_id = var.account_id
  # ... (API keys, configuration details)
}

# 2. SASE Platform (Mapped from Central Box)
# Configures Gateway (FWaaS/SWG), ZTNA Access Applications, and the Central Policy Engine.

# Defines the Cloudflare Gateway Policy (Network Services / Firewall-as-a-Service)
resource "cloudflare_zero_trust_gateway_policy" "block_malware" {
  name       = "Block Known Malware & Phishing"
  account_id = var.account_id
  rule_settings = {
    block_page_enabled = true
  }
  traffic = "any(dns.host.category[*] == 12345) or any(app.category == 7)" # Mapped from "Security Services"
  action  = "block"
  enabled = true
}

# Defines an Access Application (Zero Trust Network Access / ZTNA)
resource "cloudflare_zero_trust_access_application" "hr_portal" {
  name       = "HR Portal (Self-Hosted)"
  domain     = "hr.school.edu"
  account_id = var.account_id
  session_duration = "24h"
}

# Defines a Policy Rule for the HR Portal Application (Mapped from "Policy Engine")
resource "cloudflare_zero_trust_access_policy" "hr_access_rule" {
  application_id = cloudflare_zero_trust_access_application.hr_portal.id
  name           = "Require HR Group + Valid Device Posture"
  precedence     = "1"
  decision       = "allow"

  include = [{
    group = [cloudflare_zero_trust_access_group.employees.id]
  }]

  # Enforces Device Posture check (CrowdStrike)
  require = [{
    device_posture = [cloudflare_zero_trust_device_posture_integration.crowdstrike_posture.id]
  }]
}

# 3. Resources (Mapped from Right-Hand Icons)
# These are existing resources protected by the SASE policies defined above.

output "protected_application_domain" {
  value = cloudflare_zero_trust_access_application.hr_portal.domain
  description = "The secured endpoint for the SaaS/self-hosted application."
}


# CrowdStrike Falcon Platform Configuration (Infrastructure-as-Code)
# Models the endpoint sensor deployment, behavioral telemetry ingestion, 
# and real-time device posture mapping for the Tri-Star Plan.

terraform {
  required_version = ">= 1.5.0"
  required_providers {
    crowdstrike = {
      source  = "CrowdStrike/crowdstrike"
      version = ">= 0.0.83" #
    }
  }
}

# 1. Authentication & Provider Configuration
provider "crowdstrike" {
  client_id     = var.falcon_client_id     #
  client_secret = var.falcon_client_secret #
  cloud         = "us-1"                     #
}

# 2. Endpoint Sensor Deployment & Host Grouping (Sensor Layer)
# Configures dynamic host groupings to categorize school assets (laptops, servers, workstations)
resource "crowdstrike_host_group" "school_endpoints" {
  name        = "School District Managed Endpoints"
  description = "Managed workstations and faculty laptops running Falcon sensor"
  assignment_rule = "tags/contains 'falcon-agent=true'"
}

# 3. Behavioral Prevention & Detection Policies (Intelligence Layer)
# Configures prevention settings to identify Indicators of Attack (IOAs) locally
resource "crowdstrike_sensor_update_policy" "sensor_rollout" {
  name        = "Automated Sensor Update Policy"
  description = "Ensures up-to-date sensor builds across all campus nodes"
  platform    = "Windows"
  settings = {
    sensor_version = "latest"
    uninstall_protection = "ENABLED"
  }
}

# 4. Zero Trust Integration & Posture Scoring (ZTA Integration Plane)
# Streams real-time device health metrics and trust scores to identity providers and policy engines
resource "crowdstrike_zta_assessment" "posture_telemetry" {
  enabled     = true
  refresh_rate = "real-time"
  
  # Feeds telemetry indicators (vulnerability, OS state, behavioral risk) 
  # directly to the Cloudflare/Aruba Policy Administrator (PA)
  exposures_weight    = 40
  os_version_weight   = 30
  sensor_config_weight = 30
}

# Output parameters for cross-platform integration (Cloudflare / Aruba)
output "crowdstrike_cid" {
  value       = var.falcon_cid
  description = "Customer ID used to bind endpoints to the Falcon Threat Graph."
  sensitive   = true
}