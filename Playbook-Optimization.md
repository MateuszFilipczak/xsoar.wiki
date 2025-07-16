

## Workers
- Check currently active workers in `System Diagnostics` tab
- To check the workers utilisation add to your instance url `/workers/status`
- Set **Run without a worker** playbook task only for `Sleep` task.

## Classification & Mapping
- Use mapping when possible (Incident Mapper, Task Mapping)
- When possible avoid using `setIncident` command in playbook

## Sub-playbooks
- Encapsulate set of task into the small playbooks to avoid big structures.

## Big playbook tasks
- Use `getInvPlaybookMetaData` task to identify large task objects in the executed playbook. Use in **Work Plan** section.