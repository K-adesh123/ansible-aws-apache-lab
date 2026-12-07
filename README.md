# FASHSYST — Ansible AWS Apache lab

Hands-on DevOps portfolio by Blinky. This lab explored configuration management on Ubuntu EC2 using Ansible inventory, YAML playbooks, Jinja2 templates, variables, handlers and reusable roles. It also tested configuration drift and remediation.

## Run the project

The main entry point is `site.yml`, which calls the reusable Apache role. The earlier standalone labs remain available for learning.

Prerequisites: Ansible on the control machine, an Ubuntu EC2 target reachable over SSH, an authorized SSH key loaded into an SSH agent or supplied locally, and sudo access on the target.

```bash
git clone https://github.com/K-adesh123/ansible-aws-apache-lab.git
cd ansible-aws-apache-lab
cp inventory.example.ini inventory.ini
# Edit inventory.ini with your own reachable target address.
ansible webservers -i inventory.ini -m ping
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml --check --diff
ansible-playbook -i inventory.ini site.yml
ansible-playbook -i inventory.ini site.yml
```

The second actual deployment should report zero changes once the desired state is reached. Check mode is a preview, not proof of a successful deployment. Verify Apache configuration with `apache2ctl configtest` on the target and check the HTTP response from an authorized client.

The role installs and enables Apache, deploys the templated webpage and configuration, enables the late-loading `zz-fashsyst` configuration, removes obsolete configuration, and validates and reloads Apache when notified. The example inventory uses a documentation-only IP address. Keep the real inventory and credentials local.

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

These are original lab photographs, cropped for readability and to omit the browser address. This repository includes the original playbooks, reusable role, templates, example inventory and execution evidence. The real inventory remains local. The HTTP staging demo is not a production HTTPS deployment. Never commit PEM keys, credentials or live inventory addresses.
