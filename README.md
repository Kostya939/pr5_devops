# 📝 Django Blog

Простий блог на **Django**, створений у межах **практичної роботи №5**.

---

## ⚙️ Встановлення
```bash
git clone https://github.com/USERNAME/devops_pr5.git
cd devops_pr5
py -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

## 🚀 Запуск
```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```
Відкрити у браузері:
```
🏠 Головна сторінка → http://127.0.0.1:8000/
🔑 Адмінка → http://127.0.0.1:8000/admin/