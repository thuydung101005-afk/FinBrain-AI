# FinBrain AI — Ứng dụng Quản lý Chi tiêu Cá nhân Thông minh

**FinBrain AI** là ứng dụng quản lý tài chính cá nhân đa nền tảng (Web & Android) theo phương pháp **6 Chiếc Hũ (6 Jars)**, tích hợp kiến trúc **AI Bộ não Ba tầng (3-Brain AI Architecture)** để phân loại giao dịch tiếng Việt tốc độ cao, phát hiện chi tiêu bất thường và tư vấn tài chính cá nhân hóa.

---

## Tính năng nổi bật

- **Phân loại giao dịch thông minh (AI Brain 1 — Hybrid Pipeline):**
  - **Layer 1 (Local FastText + TF-IDF):** Xử lý nhanh các giao dịch tiếng Việt phổ biến (< 0.1s, không tốn chi phí API).
  - **Layer 2 (Gemini Fallback):** Tự động chuyển sang Gemini (`gemini-2.5-flash`) khi độ tin cậy thấp, đồng thời lưu dữ liệu vào SQLite để tái huấn luyện mô hình.
- **Phân tích & Cảnh báo chi tiêu (AI Brain 2):**
  - Phát hiện chi tiêu tăng đột biến (Spike Detection) và tốc độ đốt tiền (Burn Rate Check).
  - Tự động tổng hợp & gửi báo cáo tài chính hàng tháng qua Email (SMTP).
- **Trợ lý Hội thoại Tài chính (AI Brain 3):**
  - Hỏi đáp trực tiếp về tình hình thu/chi, số dư từng hũ và gợi ý tối ưu ngân sách.
- **Quản lý 6 Chiếc Hũ & Giao dịch định kỳ:**
  - Tùy chỉnh tỷ lệ phân bổ các hũ, theo dõi lịch sử giao dịch, hỗ trợ giao dịch định kỳ.
- **Đóng gói Android (Capacitor):**
  - Hỗ trợ build trực tiếp sang ứng dụng Android thông qua Capacitor.

---

## Công nghệ sử dụng

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS v4, Recharts, Motion, Lucide React
- **Backend:** Node.js, Express, TypeScript (`tsx`), SQLite (`better-sqlite3`), JWT, Bcrypt, Nodemailer
- **AI Service:** Python, FastAPI, Uvicorn, FastText, Scikit-learn (TF-IDF), Google GenAI SDK (`gemini-2.5-flash`)
- **Mobile:** Capacitor (`@capacitor/android`)

---

## Cấu trúc thư mục chính

```text
├── src/                  # Mã nguồn Frontend (React + TypeScript)
├── public/               # Tài nguyên tĩnh (hình ảnh, mascot)
├── android/              # Dự án Android (Capacitor)
├── server.ts             # Backend API chính (Express)
├── database.ts           # Khởi tạo & truy vấn SQLite
├── authRoutes.ts         # Xác thực người dùng (JWT + Bcrypt)
├── analyzeService.ts     # Dịch vụ phân tích bất thường chi tiêu
├── emailService.ts       # Dịch vụ gửi email báo cáo tháng
├── ai_service.py         # FastAPI AI Brain 1 (FastText + TF-IDF + Gemini)
├── auto_pruner.py        # Lọc & làm sạch dữ liệu huấn luyện
├── generate_data.py      # Sinh dữ liệu huấn luyện bằng Gemini
├── retrain_core.py       # Huấn luyện lại mô hình FastText
├── eval_accuracy.py      # Đánh giá độ chính xác mô hình
└── .env.example          # Mẫu cấu hình biến môi trường
```

---

## Hướng dẫn cài đặt & chạy cục bộ

### 1. Yêu cầu môi trường
- **Node.js** >= 18
- **Python** >= 3.10

### 2. Cấu hình biến môi trường
Sao chép file `.env.example` thành `.env` và điền các khóa API của bạn:

```bash
cp .env.example .env
```

### 3. Cài đặt dependencies
**Frontend & Backend (Node.js):**
```bash
npm install
```

**AI Service (Python):**
```bash
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

pip install -r requirements.txt
```

### 4. Khởi chạy ứng dụng
Chạy **AI Service** (cổng mặc định `8000`):
```bash
uvicorn ai_service:app --reload --port 8000
```

Chạy **Backend + Frontend** (cổng `3001` & `3000`):
```bash
npm run dev
```

### 5. Kiểm tra & Build
```bash
npm run lint    # Kiểm tra TypeScript (tsc --noEmit)
npm run build   # Build production vào thư mục dist/
```
