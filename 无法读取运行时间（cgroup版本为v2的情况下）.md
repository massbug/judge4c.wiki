更换 cgroup（Control Groups）版本，通常是从默认的 cgroup v2 切换为 cgroup v1。这需要修改内核启动参数，并重启系统。
以下是详细步骤：

---

## ✅ 查看当前使用的 cgroup 版本

```bash
mount | grep cgroup
```

或者使用：

```bash
cat /proc/filesystems | grep cgroup
```

如果看到 `cgroup2`，说明当前使用的是 cgroup v2。

---

## 🔄 切换 cgroup 版本（v2 ↔ v1）

### 步骤 1：编辑 GRUB 配置文件

使用文本编辑器打开：

```bash
sudo nano /etc/default/grub
```

找到这行：

```bash
GRUB_CMDLINE_LINUX_DEFAULT="quiet"
```

将其修改为：

* **如果你想切换到 cgroup v1（从 cgroup v2 切换）**，添加：

  ```bash
  GRUB_CMDLINE_LINUX_DEFAULT="quiet systemd.unified_cgroup_hierarchy=0"
  ```

* **如果你想启用 cgroup v2（默认就是 v2）**，也可以显式添加：

  ```bash
  GRUB_CMDLINE_LINUX_DEFAULT="quiet systemd.unified_cgroup_hierarchy=1"
  ```

---

### 步骤 2：更新 GRUB 配置

```bash
sudo update-grub
```

---

### 步骤 3：重启系统

```bash
sudo reboot
```

---

### 步骤 4：验证更改是否生效

重启后再次运行：

```bash
mount | grep cgroup
```

如果看到多个 `cgroup` 子系统（如 `cpu`, `memory` 等）挂载，说明是 cgroup v1；
如果看到 `cgroup2` 单一挂载点，说明是 cgroup v2。

你也可以使用 systemd 工具验证：

```bash
systemctl status
```

如果 systemd 在 cgroup v1 下运行，它会显示相应信息。

---

## 📌 注意事项

* **cgroup v2 在某些容器环境（如 Docker）中可能不完全兼容老版本运行时。**
* **更改可能影响容器运行（如 Docker、Kubernetes），建议确认目标系统或服务是否支持对应版本。**

