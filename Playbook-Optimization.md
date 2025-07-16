

## Workers
- Check currently active workers in `System Diagnostics` tab
- To check the workers utilisation add to your instance url `/workers/status`
- Set **Run without a worker** playbook task only for `Sleep` task.

## Classification & Mapping
- Use mapping when possible (Incident Mapper, Task Mapping)
- When possible avoid using `setIncident` command in playbook