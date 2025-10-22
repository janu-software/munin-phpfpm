## PHP FPM Munin Plugin
A PHP FPM Munin Plugin for monitoring PHP FPM pools. Written in Python 3, depends on JSON gem. Compatible with PHP FPM 7.x–8.x.

### Features
- Monitors key PHP FPM metrics: accepted connections, listen queue, active processes, idle processes, max active processes, max children reached, and slow requests.
- Supports multiple PHP FPM pools.
- Configurable via environment variables.

### Installation
1. Ensure you have Python 3 and the JSON gem installed:
   ```bash
   pip install json
   ```
2. Download the plugin script and place it in your Munin plugins directory (e.g., `/etc/munin/plugins/`):
   ```bash
   wget https://raw.githubusercontent.com/janu-software/munin-phpfpm/refs/heads/master/phpfpm_status -O /etc/munin/plugins/phpfpm_status
   chmod +x /etc/munin/plugins/phpfpm_status
   ```
3. Create symlinks for each PHP FPM pool you want to monitor:
   ```bash
   ln -s /etc/munin/plugins/phpfpm_status /etc/munin/plugins/phpfpm-{your_pool_name}
   ```
4. Restart the Munin node to apply changes:
   ```bash
    service munin-node restart
    ```
### Configuration
Create configuration files in `/etc/munin/plugin-conf.d/` to specify the PHP FPM pools to monitor. Example configuration:
#### File: /etc/munin/plugin-conf.d/phpfpm
```ini
[phpfpm-{your_pool_name}]
env.url http://127.0.0.1/status?json
```
