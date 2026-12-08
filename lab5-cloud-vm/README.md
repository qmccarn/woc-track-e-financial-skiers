# Lab 5: Creating a Virtual Machine in Google Cloud (course Milestone 5: Cloud Platform Evaluation)

**Author:** Quinn McCarn · **Submitted:** Oct 4, 2026 · **Tool:** Google Cloud Compute Engine (Qwiklabs sandbox project)

The lab's scenario is a startup choosing cloud infrastructure. Compute Engine is Infrastructure as a Service: the business rents computing power on demand instead of buying and maintaining its own servers.

| File | Description |
|---|---|
| `Lab5_Cloud_VM_Submission.pdf` | The submitted write-up: both screenshots, the cost and capability recommendation, and the learning-outcomes reflection |
| `screenshots/` | The two screenshots from the submission, at full resolution |

**What was built:** two VM instances (`gcelab`, `gcelab2`) in zone `europe-west1-b`. The nginx web server was installed on `gcelab`, and its welcome page loads from the VM's external IP. The project, account, and IP addresses in the screenshots belong to a temporary Qwiklabs sandbox that was deleted when the lab ended.

**Recommendation from the write-up:** the configuration costs about **$27 a month**, which is reasonable for a small startup's traffic. If the customer base grew about tenfold, the business would need a more powerful setup. Cost and capability rise together.

## How it carries over to WOC

WOC wants "a staged, affordable solution suitable for a mid-sized company with limited IT staff." Lab 5 shows the reasoning behind that kind of choice. Rented cloud capacity lets WOC start small, at a known monthly cost and with no servers to maintain. It can then scale up as the Financial Information System and its dashboards take on more stores, starting with the planned fourth location. The same tradeoff applies: a cheaper setup means less headroom, so capacity should be planned before a big jump in users or data.

## Screenshots

| What it shows | Screenshot |
|---|---|
| nginx welcome page served from the VM's external IP | ![nginx on the VM](screenshots/01_nginx_web_server_on_vm_external_ip.png) |
| Compute Engine VM instances list (both VMs running) | ![VM instances](screenshots/02_compute_engine_vm_instances.png) |
