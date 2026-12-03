# lorry_dispect_job

Here is a complete `README.md` summarizing everything built, migrated, and configured for the **Grabbies Fleet & Dispatch System**. You can copy this directly or save it to `~/grabbies/README.md` on `L490`.

```markdown
# 🚛 Grabbies Fleet & Dispatch System

A unified, PostgreSQL-backed fleet dispatch dashboard and Telegram driver kiosk system running on `L490` over Tailscale (`100.113.102.1`).

---

## 1. Key Changes Completed

* **PostgreSQL & pgAdmin Migration:** Replaced flat JSON storage (`dispatch_board.json` / `users.json`) with a containerized PostgreSQL 16 database (`grabbies-postgres`) and pgAdmin 4 web UI (`grabbies-pgadmin`) linked on an internal Docker bridge network (`grabbies-net`). Migrated all existing users (`5`), driver statuses (`1`), and dispatch orders (`7`).
* **Unified Single-Port Multipage Web App (`port 8501`):** Merged the live driver board (`8501`) and dispatcher console (`8502`) into a single Streamlit application (`~/grabbies/app_8501.py`) with shared session authentication and a high-contrast 10-second auto-refresh status banner.
* **Role-Based Access Control (`admin`, `dispatcher`, `driver`):** Added a dedicated `dispatcher` role and separated navigation views so drivers only see their live board and shift/completion controls, while dispatchers and admins get full management tabs without inflating the active `👤 Driver` count.
* **"One Function, One UI" Dispatcher Workflow:**
  * **Live Dispatch Board (`/`):** Real-time fleet metrics, status legend, and driver shift controls.
  * **Create Job (`/create`):** Dedicated job creation screen with zero auto-refresh.
  * **Assign Job (`/assign`):** Dedicated driver assignment and SLA update screen.
  * **Remove Job (`/remove`):** Separated from job assignment; requires selecting a removal category and entering a mandatory removal reason.
  * **Job History (`/history`):** Full audit archive of completed and removed jobs, including timestamps, removal reasons, and the user who removed them.
* **Full Telegram Sync (`deliveryBOT` & Status Cards):** Updated `delivery_menu.py` (`grabbies-delivery.service`) and `render_board.py` to read and write directly to PostgreSQL so Telegram sign-ins, job claims, status updates, and web actions stay 100% synchronized.

---

## 2. System Architecture & Services

| Component | Service / Container | Port / Host | Purpose |
| :--- | :--- | :--- | :--- |
| **PostgreSQL 16** | `grabbies-postgres` (Docker) | `5432` (`grabbies-net`) | Primary relational database (`users`, `drivers`, `dispatches`) |
| **pgAdmin 4** | `grabbies-pgadmin` (Docker) | `http://100.113.102.1:5050` | Web database management and SQL query console |
| **Web Dashboard** | `grabbies-dashboard.service` (systemd) | `http://100.113.102.1:8501` | Unified Streamlit web app (`app_8501.py`) |
| **Telegram Kiosk Bot** | `grabbies-delivery.service` (systemd) | Telegram (`deliveryBOT`) | Driver DM kiosk (`delivery_menu.py`) synced with PostgreSQL |
| **Telegram Status Card** | `render_board.py` (CLI / Subprocess) | Telegram API | Pushes live 2-row status cards + port `8501` Tailscale link |

---

## 3. Credentials & Access

### Web App (`http://100.113.102.1:8501`)
| Role | Username | PIN | Permissions |
| :--- | :--- | :--- | :--- |
| **Admin** | `admin` | `1234` | Full access to all 5 tabs |
| **Job Dispatcher** | `dispatcher` | `5555` | Live Board, Create, Assign, Remove (w/ reason), Job History |
| **Driver** | `jing` | `1111` | Live Board, shift sign-in/off, finish assigned runs |
| **Driver** | `ahmad` | `2222` | Live Board, shift sign-in/off, finish assigned runs |
| **Driver** | `ktan` | `3333` | Live Board, shift sign-in/off, finish assigned runs |

### pgAdmin (`http://100.113.102.1:5050`)
* **pgAdmin Login:** `admin@grabbies.com` / `grabbies_pass`
* **Database Server Connection (`Grabbies DB`):**
  * **Host:** `grabbies-postgres` (via `grabbies-net` Docker network)
  * **Port:** `5432`
  * **Database:** `grabbies`
  * **Username:** `grabbies_user`
  * **Password:** `grabbies_pass`

---

## 4. Project File Structure (`~/grabbies/`)

```text
~/grabbies/
├── db.py                   # PostgreSQL connection helper, schema init, and JSON migration script
├── auth_helper.py          # Shared login gate, role badges, and driver shift DB updates
├── app_8501.py             # Main Streamlit multipage app (5 One-Function-One-UI pages)
├── delivery_menu.py        # Telegram driver kiosk bot (PostgreSQL-backed)
├── render_board.py         # Telegram live status card generator (PostgreSQL-backed)
├── pgdata/                 # Persistent PostgreSQL volume
└── pgadmin/                # Persistent pgAdmin configuration volume (UID 5050)

```

---

## 5. Quick Operations & Maintenance Commands

```bash
# Check systemd services
systemctl --user status grabbies-dashboard.service grabbies-delivery.service --no-pager

# Restart web app or Telegram bot
systemctl --user restart grabbies-dashboard.service
systemctl --user restart grabbies-delivery.service

# Check Docker database containers
sudo docker ps --filter "name=grabbies-"

# Manually push a Telegram status card
~/dashboard-env/bin/python ~/grabbies/render_board.py

```

```

If you want to save this directly into your project folder on `L490`, run `cat << 'EOF' > ~/grabbies/README.md` with the block above.

```
