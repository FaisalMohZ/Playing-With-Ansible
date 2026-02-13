# Day 2 – SSH, Inventory & Multi-Node Control

Goals:
- Configure SSH key authentication
- Validate connectivity to multiple nodes
- Group-based targeting
- Test privilege escalation

Validation Commands:

ansible -i inventory.ini ubuntu -m ping
ansible -i inventory.ini ubuntu -m command -a "whoami" -b

Key Lessons:
- SSH stability is critical
- Inventory grouping simplifies targeting
