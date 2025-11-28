# Ansible_Deployment_Stage5

Task 2.5 & 2.6 winning solution:
• One-playbook compliant
• Fully dynamic Jinja2 nginx.conf.j2 (domain, port, logs, HSTS)
• Complete SSL automation: Certbot + auto-renew cron + HTTPS redirect
• Clean handlers, validation, no SSH debugging needed
• Works for both staging & production via group_vars
• Includes all fixes for broken deploy.yml, vault, ansible.cfg, etc.

Use this as a template whenever you get "Nginx + SSL + Certbot + CloudWatch" task again.
Just change domain/app_port/project_name and you're done in 15 mins.
