# FASHSYST — Ansible AWS Apache lab

Hands-on DevOps portfolio by Blinky. This lab explored configuration management on Ubuntu EC2 using Ansible inventory, YAML playbooks, Jinja2 templates, variables, handlers and reusable roles. It also tested configuration drift and remediation.

## Evidence

### 1. Apache installation

![Apache installation](screenshots/01-apache-installation.webp)

### 2. Jinja2 deployment and idempotency

![Jinja2 deployment and idempotency](screenshots/02-jinja2-deployment-idempotency.webp)

### 3. FASHSYST staging webpage (HTTP lab)

![FASHSYST staging webpage (HTTP lab)](screenshots/03-fashsyst-webpage.webp)

### 4. Handler lookup error — troubleshooting evidence

![Handler lookup error — troubleshooting evidence](screenshots/04-handler-troubleshooting.webp)

### 5. Apache configtest: Syntax OK; earlier handler check was skipped

![Apache configtest: Syntax OK; earlier handler check was skipped](screenshots/05-apache-configuration-validation.webp)

### 6. Reusable Apache role

![Reusable Apache role](screenshots/06-reusable-role.webp)

### 7. Configuration drift detection

![Configuration drift detection](screenshots/07-configuration-drift-detected.webp)

### 8. Restored configuration verification

![Restored configuration verification](screenshots/08-restored-configuration.webp)

### 9. Final idempotency check

![Final idempotency check](screenshots/09-final-idempotency.webp)

## Scope

These are original lab photographs, cropped for readability and to omit the browser address. This repository currently documents evidence; the original playbooks and inventories remain in the local class5-ansible-project and have not been uploaded. The HTTP staging demo is not a production HTTPS deployment. Never commit PEM keys, credentials or live inventory addresses.
