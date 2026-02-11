# Database SQL for Pemrograman PL/SQL

Dokumen ini menyajikan **alur query** untuk kebutuhan video presentasi CRUD dengan urutan:

1. Insert Team
2. Insert User
3. Insert Project
4. Insert Ticket Phases
5. Create Ticket
6. Assign User ke Ticket
7. Add Label ke Ticket
8. Update Ticket
9. Delete Ticket

> **Catatan:**
>
> * Skema memakai `uuid DEFAULT gen_random_uuid()`, pastikan extension aktif.
> * Query di bawah menggunakan **CTE** agar hasil `id` langkah sebelumnya bisa langsung dipakai di langkah berikutnya.
> * Jalankan dari atas ke bawah.

---

## 0) Prasyarat

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
```

---

## 1) INSERT TEAM → 2) INSERT USER → 3) INSERT PROJECT → 4) INSERT PHASES → 5) CREATE TICKET

> Bagian ini membuat **Team**, **Role (opsional)**, **User**, **Project**, **Phases**, lalu **1 Ticket** dalam satu eksekusi.

```sql
WITH
-- (Opsional) buat role
r AS (
  INSERT INTO roles (name)
  VALUES ('Admin')
  RETURNING id
),

-- 1) insert team
team AS (
  INSERT INTO teams (name)
  VALUES ('Team Alpha')
  RETURNING id
),

-- 2) insert user
usr AS (
  INSERT INTO users (email, name, password, role_id)
  VALUES (
    'user1@mail.com',
    'User One',
    'hashed_password_here',
    (SELECT id FROM r) -- jika tidak mau role, isi NULL
  )
  RETURNING id
),

-- 3) insert project
proj AS (
  INSERT INTO projects (team_id, name, slug, description, created_by)
  VALUES (
    (SELECT id FROM team),
    'Project Manajemen Ticket',
    'manajemen-ticket',
    'Aplikasi manajemen ticket sederhana',
    (SELECT id FROM usr)
  )
  RETURNING id
),

-- 4) insert phases
phase_todo AS (
  INSERT INTO ticket_phases (name, "order", project_id)
  VALUES ('To Do', 1, (SELECT id FROM proj))
  RETURNING id
),
phase_doing AS (
  INSERT INTO ticket_phases (name, "order", project_id)
  VALUES ('In Progress', 2, (SELECT id FROM proj))
  RETURNING id
),
phase_done AS (
  INSERT INTO ticket_phases (name, "order", project_id)
  VALUES ('Done', 3, (SELECT id FROM proj))
  RETURNING id
),

-- 5) create ticket
new_ticket AS (
  INSERT INTO tickets (
    project_id,
    title,
    description,
    phase_id,
    created_by,
    reference_code,
    start_date,
    due_date,
    "order",
    is_task,
    parent_id
  )
  VALUES (
    (SELECT id FROM proj),
    'Buat halaman login',
    'Implementasi login + JWT',
    (SELECT id FROM phase_todo),
    (SELECT id FROM usr),
    'A0001',
    now(),
    now() + interval '3 days',
    1,
    false,
    NULL
  )
  RETURNING id
)

SELECT
  (SELECT id FROM team)       AS team_id,
  (SELECT id FROM usr)        AS user_id,
  (SELECT id FROM proj)       AS project_id,
  (SELECT id FROM phase_todo) AS phase_todo_id,
  (SELECT id FROM phase_doing) AS phase_doing_id,
  (SELECT id FROM phase_done) AS phase_done_id,
  (SELECT id FROM new_ticket) AS ticket_id;
```

> Simpan output `team_id`, `user_id`, `project_id`, `phase_doing_id`, `ticket_id` untuk langkah berikutnya.

---

## 6) ASSIGN USER ke TICKET

```sql
INSERT INTO assigned_to_tickets (ticket_id, user_id)
VALUES (
  '00000000-0000-0000-0000-000000000000', -- ticket_id
  '00000000-0000-0000-0000-000000000000'  -- user_id
)
RETURNING *;
```

---

## 7) ADD LABEL → PASANG LABEL ke TICKET

> Bagian ini membuat label untuk project, lalu memasang label tersebut ke ticket.

```sql
WITH
lbl AS (
  INSERT INTO ticket_labels (name, project_id)
  VALUES (
    'Bug',
    '00000000-0000-0000-0000-000000000000' -- project_id
  )
  RETURNING id
),
link AS (
  INSERT INTO labeled_tickets (ticket_id, ticket_label_id)
  VALUES (
    '00000000-0000-0000-0000-000000000000', -- ticket_id
    (SELECT id FROM lbl)
  )
  RETURNING *
)
SELECT * FROM link;
```

---

## 8) UPDATE TICKET (contoh: pindah phase + ubah due_date)

```sql
UPDATE tickets
SET phase_id = '00000000-0000-0000-0000-000000000000', -- contoh: phase_doing_id
    due_date = now() + interval '7 days',
    updated_at = now()
WHERE id = '00000000-0000-0000-0000-000000000000' -- ticket_id
RETURNING *;
```

---

## 9) READ (tampilkan ticket lengkap untuk demo)

```sql
SELECT
  tk.id,
  tk.reference_code,
  tk.title,
  ph.name AS phase,
  u.name AS creator,
  COALESCE(string_agg(DISTINCT lb.name, ', '), '-') AS labels,
  COALESCE(string_agg(DISTINCT au.name, ', '), '-') AS assignees
FROM tickets tk
JOIN ticket_phases ph ON ph.id = tk.phase_id
JOIN users u ON u.id = tk.created_by
LEFT JOIN labeled_tickets lt ON lt.ticket_id = tk.id
LEFT JOIN ticket_labels lb ON lb.id = lt.ticket_label_id
LEFT JOIN assigned_to_tickets att ON att.ticket_id = tk.id
LEFT JOIN users au ON au.id = att.user_id
WHERE tk.id = '00000000-0000-0000-0000-000000000000' -- ticket_id
GROUP BY tk.id, tk.reference_code, tk.title, ph.name, u.name;
```

---

## 10) DELETE TICKET (otomatis hapus relasi karena ON DELETE CASCADE)

Karena FK di tabel relasi memakai **ON DELETE CASCADE**, cukup hapus ticket:

```sql
DELETE FROM tickets
WHERE id = '00000000-0000-0000-0000-000000000000';
```

---

## (Opsional) Cleanup Demo (hapus project → team → user)

> Hati-hati: menghapus project akan ikut menghapus phases/tickets/relasi karena cascade.

```sql
-- hapus project
DELETE FROM projects
WHERE id = '00000000-0000-0000-0000-000000000000';

-- hapus user
DELETE FROM users
WHERE id = '00000000-0000-0000-0000-000000000000';

-- hapus team
DELETE FROM teams
WHERE id = '00000000-0000-0000-0000-000000000000';
```

