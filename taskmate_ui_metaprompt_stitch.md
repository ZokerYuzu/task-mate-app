# 🎨 META PROMPT — TaskMate UI/UX Design for Google Stitch

---

## 🖌️ COLOR PALETTE

| Role | Color Name | Hex Code |
|---|---|---|
| Primary | Deep Indigo | `#3D52A0` |
| Secondary | Slate Blue | `#7091E6` |
| Accent | Soft Lavender | `#8697C4` |
| Background (Light) | Ghost White | `#F5F6FA` |
| Surface / Card | Pure White | `#FFFFFF` |
| Text Primary | Charcoal | `#1E2235` |
| Text Secondary | Cool Gray | `#6B7280` |
| Success / Done | Emerald Green | `#22C55E` |
| Warning / Near Deadline | Amber | `#F59E0B` |
| Danger / Overdue | Soft Red | `#EF4444` |
| Border / Divider | Light Gray | `#E5E7EB` |

> **Design Mood:** Clean, professional, academic — tenang di mata, terstruktur, dan mudah dipindai secara visual.

---

## 📐 TYPOGRAPHY

- **Font Family:** `Inter` (Google Fonts)
- **Heading:** Inter SemiBold (600), sizes 24–32px
- **Subheading:** Inter Medium (500), sizes 16–20px
- **Body:** Inter Regular (400), 14–16px
- **Label/Badge:** Inter Medium (500), 12px

---

## 🗂️ HALAMAN YANG HARUS DIDESAIN

---

### 1. 🔐 HALAMAN LOGIN

**Prompt untuk Stitch:**

> Design a clean and professional **Login Page** for a web app called **TaskMate – Student Task Management System**. Use a split-layout: left side shows a full-height illustration or gradient background using deep indigo (`#3D52A0`) with the TaskMate logo, app name in white bold Inter font, and a short tagline *"Kelola tugasmu. Raih prestasi."*. Right side has a white card centered with: a small TaskMate logo at top, heading **"Selamat Datang"**, subtext **"Masuk ke akun kamu untuk mulai mengelola tugas"**, an email input field, a password input field with show/hide toggle, a blue primary button labeled **"Masuk"** in full width, a divider line with text "atau", a ghost button **"Daftar Sekarang"**, and a small footer text. Use Ghost White (`#F5F6FA`) as page background, `#3D52A0` for the primary button, and Inter as the font. Keep spacing generous and inputs rounded (border-radius: 10px). No distracting elements — clean, minimal, trustworthy.

---

### 2. 📝 HALAMAN REGISTRASI

**Prompt untuk Stitch:**

> Design a **Register Page** for **TaskMate**, consistent with the login page style. Use the same split-layout with left-side deep indigo branding panel. Right side white card should contain: heading **"Buat Akun Baru"**, subtext **"Isi data di bawah untuk memulai"**, three input fields — Nama Lengkap, Email, Password — plus a Confirm Password field, a full-width primary button **"Daftar"** in `#3D52A0`, and a link **"Sudah punya akun? Masuk"** below. All inputs have rounded corners, subtle border `#E5E7EB`, and a focus ring in slate blue `#7091E6`. Use Ghost White background and Inter font throughout.

---

### 3. 🏠 HALAMAN DASHBOARD

**Prompt untuk Stitch:**

> Design a **Dashboard Page** for **TaskMate – Student Task Management System**. The layout uses a fixed left sidebar and a main content area. 
>
> **Sidebar (width 240px):** Background `#3D52A0` (deep indigo). Top: TaskMate logo + app name in white. Navigation items with white icons and text: Dashboard (active with white pill highlight), Tugas Saya, Tambah Tugas, Riwayat, Pengaturan. Bottom: user avatar, name, and logout icon.
>
> **Main Content:** Background `#F5F6FA`. Top bar with greeting text **"Halo, [Nama Pengguna] 👋"** and today's date on the right.
>
> **Stats Cards Row (4 cards):** Card 1 — "Total Tugas" with number, blue icon. Card 2 — "Tugas Selesai" with green checkmark icon. Card 3 — "Menunggu Deadline" with amber clock icon. Card 4 — "Terlambat" with red alert icon. Cards use white background, subtle box-shadow, rounded corners (12px), and colored icon backgrounds (soft tints).
>
> **Below stats:** A section titled **"Tugas Mendekati Deadline"** showing 3 task cards in a row. Each card shows: task title (bold), course/subject label, deadline date with a colored badge (green = aman, amber = segera, red = terlambat), a progress indicator or status chip, and a "Lihat Detail" link in slate blue. Use Inter font throughout, generous padding, no borders except subtle shadow.

---

### 4. ✅ HALAMAN DAFTAR TUGAS

**Prompt untuk Stitch:**

> Design a **Daftar Tugas (Task List) Page** for **TaskMate**. Keep the same sidebar as the dashboard. Main content has:
>
> **Header row:** Page title **"Tugas Saya"** on the left, and a button **"+ Tambah Tugas"** on the right with background `#3D52A0` and white text, rounded 8px.
>
> **Filter/Tab row:** Three tab pills — "Semua", "Belum Selesai", "Selesai" — in rounded pill style. Active tab has `#3D52A0` fill and white text; inactive has white fill and gray text, border `#E5E7EB`.
>
> **Search bar:** A full-width rounded input with magnifier icon inside, placeholder "Cari tugas...", border `#E5E7EB`.
>
> **Task List Table or Card Grid (prefer card grid, 1 column):** Each task card contains: a colored left border (green for done, amber for pending, red for overdue), task title in bold charcoal, short description in gray, deadline date with a clock icon, status badge (pill: "Selesai" in green, "Belum" in amber), and action icons (edit pencil, delete trash) on the right. Cards are white with 8px radius and soft shadow. Add empty state illustration with text **"Belum ada tugas. Yuk tambahkan!"** when list is empty.

---

### 5. ➕ HALAMAN TAMBAH / EDIT TUGAS

**Prompt untuk Stitch:**

> Design a **Tambah Tugas (Add Task) Page** for **TaskMate**. Use same sidebar layout. Main content shows a white card (max-width 640px, centered) with:
>
> **Card Header:** Title **"Tambah Tugas Baru"** in bold charcoal, subtext "Isi detail tugas kamu di bawah ini".
>
> **Form fields (stacked, full width):**
> - Input: Judul Tugas (label above, rounded input, placeholder "Contoh: Laporan Praktikum Kimia")
> - Textarea: Deskripsi Tugas (3–4 rows, placeholder "Tambahkan catatan atau detail tugas...")
> - Date Picker: Deadline (with calendar icon inside input)
> - Dropdown/Select: Status — Belum Selesai / Selesai
>
> **Button row at bottom:** Primary button **"Simpan Tugas"** (`#3D52A0`, white text) and a ghost button **"Batal"** with gray border. Both rounded 8px.
>
> All inputs use border `#E5E7EB`, focus ring `#7091E6`, font Inter 14px. Card has padding 32px, shadow `0 4px 20px rgba(0,0,0,0.08)`, border-radius 16px.

---

### 6. 📋 HALAMAN DETAIL TUGAS

**Prompt untuk Stitch:**

> Design a **Detail Tugas (Task Detail) Page** for **TaskMate**. Same sidebar layout. Main content shows a white card (max-width 680px) with:
>
> **Top section:** Back arrow link "← Kembali ke Daftar Tugas", then task title in 24px bold charcoal, status badge (pill) next to it.
>
> **Info grid (2 columns):** Deadline (calendar icon + date), Status (checkmark icon + label), Created At date.
>
> **Description section:** Label "Deskripsi" in small semibold gray, then description text below in regular 14px charcoal.
>
> **Action buttons at bottom:** "Edit Tugas" (primary `#3D52A0`), "Tandai Selesai" (success green `#22C55E`), "Hapus Tugas" (ghost with red text `#EF4444`). Buttons are spaced with gap 12px and rounded 8px.
>
> **Deadline alert banner (conditional):** If deadline < 3 days, show a soft amber banner at top of card: ⚠️ "Deadline tugas ini kurang dari 3 hari lagi!" with amber background `#FEF3C7`, text `#92400E`.

---

### 7. 📜 HALAMAN RIWAYAT TUGAS

**Prompt untuk Stitch:**

> Design a **Riwayat Tugas (Task History) Page** for **TaskMate**. Same sidebar. Main content:
>
> **Header:** Title "Riwayat Tugas" left, optional export button right.
>
> **Timeline or list view** of completed tasks sorted by completion date (newest first). Each item: green checkmark circle on left, task title bold, completion date in gray, subject/course label as a soft blue pill badge. Alternating subtle background rows or divider lines. Empty state: illustration + "Belum ada tugas yang selesai."
>
> Use Ghost White `#F5F6FA` background, white cards, Inter font, consistent sidebar.

---

## 🧩 KOMPONEN GLOBAL (Global Components)

**Prompt untuk Stitch:**

> Design a **UI Component Library** for **TaskMate** including these reusable components. All use Inter font, color palette with primary `#3D52A0`, accent `#7091E6`, ghost white background `#F5F6FA`:
>
> 1. **Buttons:** Primary (filled indigo), Secondary (filled slate blue), Ghost (outline gray), Danger (outline red), Success (filled green). All rounded 8px, height 40px.
> 2. **Input Fields:** Default, Focus (ring `#7091E6`), Disabled (gray background), Error (red border + error text below).
> 3. **Status Badges / Pills:** "Selesai" (green `#DCFCE7` bg, `#166534` text), "Belum Selesai" (amber `#FEF3C7` bg, `#92400E` text), "Terlambat" (red `#FEE2E2` bg, `#991B1B` text).
> 4. **Task Cards:** with left accent border, title, description, deadline, status badge, action icons.
> 5. **Stats Cards:** icon left, label + value right, soft colored icon background.
> 6. **Sidebar Navigation Item:** active vs inactive states.
> 7. **Empty State:** centered illustration placeholder + heading + subtext.
> 8. **Alert Banner:** Amber warning, green success, red danger variants.

---

## 📱 RESPONSIVENESS NOTE

**Tambahkan ke setiap prompt Stitch:**

> Make sure the design is **fully responsive**. On mobile (< 768px), the sidebar collapses into a bottom navigation bar with icons only. Cards stack to full width. Maintain the same color palette and font hierarchy.

---

## 🚀 CARA PAKAI DI GOOGLE STITCH

1. Buka **Google Stitch** → New Project
2. Pilih halaman yang ingin dibuat (mulai dari **Login** atau **Dashboard**)
3. Copy paste prompt yang sesuai dari dokumen ini ke kolom prompt Stitch
4. Tambahkan catatan: *"Use Inter font, color palette with primary Deep Indigo `#3D52A0`, background Ghost White `#F5F6FA`, professional and clean academic style."*
5. Generate → Review → Iterate per halaman
6. Pastikan konsistensi sidebar dan komponen antar halaman

---

*Meta Prompt ini dibuat berdasarkan Proposal Aplikasi TaskMate – Sistem Manajemen Tugas Mahasiswa.*
