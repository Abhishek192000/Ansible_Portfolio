
# 📂 Lab 1: Automated Apache Installation (Ansible)

In this lab, I automated the deployment of a web server on **CentOS Stream 10**. This project demonstrates transitioning from manual configuration to **Infrastructure as Code (IaC)**.

---

### 📜 Solutions & Scripts
* **Ansible Playbook:** [web.yml](./web.yml)
* **Web Artifact:** [index.html](./index.html)

### 💻 Modules & Logic Covered
* **dnf module:** Package management to ensure `httpd` is present.
* **copy module:** Artifact deployment of `index.html` to the web root.
* **service module:** Service orchestration to ensure the state is `started`.
* **Execution:** `ansible-playbook web.yml --ask-become-pass`

---

### 🛠️ Lab 1 Challenges & Solutions

* **Challenge: Repository 404 & Metadata Errors**
    * **Root Cause:** Broken Docker repository links in CentOS Stream 10 were blocking the `dnf` installer.
    * **Solution:** Manually audited `/etc/yum.repos.d/`, removed corrupted `.repo` files, and performed a `dnf clean all`.

* **Challenge: YAML Syntax & Mapping Errors**
    * **Root Cause:** Strict indentation requirements and incorrect colon placement.
    * **Solution:** Mastered **Vim-based** indentation and validated the "Space-after-Colon" rule for successful execution.

* **Learning: The Core Value of Idempotency**
    * Verified that repeated executions resulted in `changed=0`, proving the automation only modifies the system if it deviates from the **"Desired State."**

