**Install Frappe, ERPNext & Excel-ERPNext**

`cd desktop`

`git clone https://github.com/frappe/frappe_docker.git`

Copy example devcontainer config from `devcontainer-example` to `.devcontainer`

`cp -R devcontainer-example .devcontainer`

**Use VSCode Remote Containers extension**

Install Remote - Containers for VSCode [VS Code Remote Container Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)

**After the extensions are installed, you can:**
* Open frappe_docker folder in VS Code. `cd frappe_docker`
* `code .`
* Launch the command, from Command Palette (Ctrl + Shift + P) `Remote-Containers: Reopen in Container`. You can also click in the bottom left corner to access the remote container menu.

**Setup first bench**
```
bench init --skip-redis-config-generation --frappe-branch version-12 --python python3.7 frappe-bench

cd frappe-bench

```
**Setup hosts**

We need to tell bench to use the right containers instead of localhost. Run the following commands inside the container:

```
bench set-config -g db_host mariadb
bench set-config -g redis_cache redis://redis-cache:6379
bench set-config -g redis_queue redis://redis-queue:6379
bench set-config -g redis_socketio redis://redis-socketio:6379
```
For any reason the above commands fail, set the values in `common_site_config.json` manually.

```
{
  "db_host": "mariadb",
  "redis_cache": "redis://redis-cache:6379",
  "redis_queue": "redis://redis-queue:6379",
  "redis_socketio": "redis://redis-socketio:6379"
}
```
**Create a new site with bench**
```
bench new-site excel_erpnext.localhost --mariadb-root-password 123 --admin-password admin --no-mariadb-socket
```
