# Migrating from your own automations

## 10. If you already had irrigation automations

You can try the integration without touching what you have: it doesn't modify automations, helpers, `configuration.yaml` or dashboards, and only uses the valves and notifications you assign to it.

While they coexist:
- set **Safety close = 0** and turn off **Close valves on startup**, otherwise the integration would also close valves opened by your automations;
- choose days or times different from your automations', so you don't water twice;
- keep in mind that the integration's liters and calendar will also count your automations' runs, as manual openings.

When you're ready: **turn off** (don't delete) your automations, re-enable the two safety options and set the days. If you change your mind, turn the automations back on and remove the integration: it takes its entities and data with it and leaves nothing else behind, apart from history in the database and any cards on your dashboards.
