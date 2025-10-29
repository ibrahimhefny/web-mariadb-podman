# Web + MariaDB with Podman

This project demonstrates a simple web application (PHP + Apache) connected to a MariaDB database using **Podman containers**.

---

## 🧩 Components
- **Web Server:** PHP 8.2 + Apache  
- **Database:** MariaDB 10.6  
- **Network:** Custom Podman bridge `mynet`

---

## ⚙️ How to Run
1. A **MariaDB container (`db1`)** hosts the database and exposes port `3306`.
2. A **Web container (`web1`)** runs PHP and connects to the database via the internal Podman network.
3. The browser accesses the web app via `http://<host_ip>:8080`.

When configured correctly, the page displays:

Connected successfully!
id: 1 - Message: Hello from MariaDB!
id: 2 - Message: PHP + MariaDB working!
