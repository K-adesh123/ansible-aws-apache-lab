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

### 10. Successful validation and reload handler execution

![Successful validation and reload handler execution](screenshots/10-handler-validation-success.webp)

### 11. Handler idempotency: unchanged rerun does not reload

![Handler idempotency: unchanged rerun does not reload](screenshots/11-handler-idempotency.webp)

### 12. HTTP 200 verification; full server header prompted further investigation

![HTTP 200 verification; full server header prompted further investigation](screenshots/12-http-verification.webp)

### 13. Reusable role: seven successful tasks and zero changes

![Reusable role: seven successful tasks and zero changes](screenshots/13-role-idempotency.webp)

### 14. Troubleshooting conflicting Apache ServerTokens directives

![Troubleshooting conflicting Apache ServerTokens directives](screenshots/14-apache-config-conflict.webp)

### 15. Obsolete Apache configuration cleanup — diff preview with validation skipped

![Obsolete Apache configuration cleanup — diff preview with validation skipped](screenshots/15-obsolete-configuration-cleanup.webp)

### 16. Apache configuration include order investigation

![Apache configuration include order investigation](screenshots/16-apache-include-order.webp)

### 17. Reusable role variables and Jinja2 template references

![Reusable role variables and Jinja2 template references](screenshots/17-role-variables-and-templates.webp)

## Scope

These are original lab photographs, cropped for readability and to omit the browser address. This repository currently documents evidence; the original playbooks and inventories remain in the local class5-ansible-project and have not been uploaded. The HTTP staging demo is not a production HTTPS deployment. Never commit PEM keys, credentials or live inventory addresses.
