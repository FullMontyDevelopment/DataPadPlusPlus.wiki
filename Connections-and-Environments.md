# Connections And Environments

Create a profile using native fields, a local file, cloud settings, or a complete provider connection string. A connection string is one opaque secret: DataPad++ stores its exact value in the operating-system credential vault and persists only a DataPad++-owned reference. It is not split or reconstructed.

Environment interpolation happens in backend memory when the value is needed. Browser preview keeps secrets in memory only.

Use environments to make target risk unmistakable:

- assign a name, color, and risk level;
- configure variables and confirmation rules;
- inherit environment context through Library folders;
- retain the environment color and target on each tab;
- combine environment rules with connection read-only mode and optional Safe Mode.

Connections start each session without a health badge. Tests and real operations supply connection/environment-specific health; query syntax or renderer failures do not mark the connection unhealthy.

Complete guides: [Create A Connection](https://datapad-plus-plus.org/docs/connections), [Use Environments](https://datapad-plus-plus.org/docs/environments), and [Safety Model](https://datapad-plus-plus.org/docs/safety-model)
