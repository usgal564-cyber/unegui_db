# Зарын Сайт - Advertisement Website

Монголын хэмжээний зарын вэб сайт, unegui.mn-ээс санаа авсан. Python Flask, PostgreSQL ашиглан хийгдсэн.

## Онцлог

- **3 үндсэн ангилал**: Үл хөдлөх хөрөнгө, Автомашин, Ажил
- **Хэрэглэгчийн систем**: Бүртгэл, нэвтрэлт, профиль удирдлага
- **Зар удирдлага**: Нэмэх, засах, устгах, идэвхжүүлэх/идэвхгүй болгох
- **Хайлт, шүүлтүүр**: Ангиллаар, үнээр, огноогоор хайх
- **Зураг оруулах**: Олон зураг оруулах боломж
- **Responsive дизайн**: Гар утас, таблет, дэлгэцэд тохиромжтой
- **Аюулгүй байдал**: Нууц үг хашлах, CSRF хамгаалалт

## Шаардлагууд

- Python 3.8+
- PostgreSQL 12+
- pip (Python package manager)

## Суулгах заавар

### 1. Repository-г татаж авах

```bash
git clone <repository-url>
cd unegui-copy
```

### 2. Virtual environment үүсгэх

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Linux/Mac
source venv/bin/activate
```

### 3. Package суулгах

```bash
pip install -r requirements.txt
```

### 4. PostgreSQL тохируулах

PostgreSQL суулгаж, database үүсгэх:

```sql
CREATE DATABASE unegui_db;
CREATE USER unegui_user WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE unegui_db TO unegui_user;
```

### 5. Тохиргоо өөрчлөх

`app.py` файлын тохиргоог өөрийн PostgreSQL тохиргоонд тааруулна:

```python
app.config['SQLALCHEMY_DATABASE_URI'] = 'postgresql://username:password@localhost/unegui_db'
```

### 6. Database үүсгэх

```bash
python init_db.py
```

Энэ нь:
- Бүх tables-г үүсгэнэ
- Admin хэрэглэгч үүсгэнэ (admin@zariin-sait.mn / admin123)
- Жишээ зарууд оруулна

### 7. Application эхлүүлэх

```bash
python app.py
```

Вэб сайт http://localhost:5000 дээр ажиллах болно.

## Файлын бүтэц

```
unegui-copy/
├── app.py                 # Flask application main file
├── init_db.py            # Database initialization script
├── requirements.txt       # Python dependencies
├── templates/            # HTML templates
│   ├── base.html        # Base template
│   ├── index.html       # Home page
│   ├── login.html       # Login page
│   ├── register.html    # Registration page
│   ├── post_ad.html     # Post advertisement form
│   ├── category.html    # Category listing
│   ├── ad_detail.html   # Advertisement detail
│   ├── my_ads.html      # User's advertisements
│   ├── edit_ad.html     # Edit advertisement
│   ├── profile.html     # User profile
│   └── forgot_password.html # Forgot password
├── static/              # Static files
│   ├── css/
│   │   └── style.css   # Custom styles
│   ├── js/
│   │   └── script.js   # JavaScript functionality
│   └── uploads/        # Uploaded images
└── README.md           # This file
```

## Database Schema

### Main Tables

1. **users** - Хэрэглэгчийн мэдээлэл
2. **advertisements** - Зарын ерөнхий мэдээлэл
3. **advertisement_images** - Зарын зурагнууд
4. **real_estates** - Үл хөдлөх хөрөнгөний мэдээлэл
5. **automobiles** - Автомашины мэдээлэл
6. **jobs** - Ажлын мэдээлэл

## Хэрэглээ

### Admin хэрэглэгч
- И-мэйл: admin@zariin-sait.mn
- Нууц үг: admin123

### Үндсэн функцууд

1. **Бүртгэл/Нэвтрэлт**: Шинэ хэрэглэгч бүртгүүлэх, нэвтрэх
2. **Зар нэмэх**: 3 ангиллын аль нэгээр зар оруулах
3. **Зар хайх**: Ангиллаар, үнээр, нэрээр хайх
4. **Зар засах**: Өөрийн зарууддаа засвар оруулах
5. **Профиль**: Хувийн мэдээлэлээ удирдах

## API Endpoints

- `GET /api/latest-ads` - Сүүлийн үеийн зарууд
- `GET /api/search` - Хайлт хийх
- `POST /api/save-ad/<id>` - Зар хадгалах
- `POST /api/report-ad/<id>` - Зар репортлох

## Тохиргоонууд

### Flask тохиргоо
- `SECRET_KEY`: Application secret key
- `SQLALCHEMY_DATABASE_URI`: Database connection string
- `UPLOAD_FOLDER`: Image upload directory
- `MAX_CONTENT_LENGTH`: Maximum file size (16MB)

### Image upload
- Дэмжигдэх формат: jpg, jpeg, png, gif, webp
- Хамгийн их хэмжээ: 16MB
- Хадгалах газар: `static/uploads/`

## Ашигласан технологи

- **Backend**: Python, Flask, SQLAlchemy
- **Database**: PostgreSQL
- **Frontend**: HTML5, CSS3, JavaScript, Bootstrap 5
- **Icons**: Font Awesome
- **Security**: Werkzeug password hashing, CSRF protection

## Хөгжүүлэлт

### Шинэ функц нэмэх
1. Шинэ route нэмэх `app.py` файлд
2. Template үүсгэх `templates/` хавтасанд
3. CSS/JavaScript нэмэх `static/` хавтасанд

### Database өөрчлөх
1. Model-д шинэ field нэмэх
2. Migration script бичих
3. `init_db.py` шинэчлэх

## Тестлэх

```bash
# Application эхлүүлэх
python app.py

# Browser-ээр нээх
http://localhost:5000
```

## Алдаа засварлах

### Түгээмэл алдаанууд

1. **Database connection error**
   - PostgreSQL ажиллаж байгаа эсэх шалгах
   - Connection string зөв эсэх шалгах

2. **Module not found**
   - `pip install -r requirements.txt` ажиллуулах

3. **Permission denied**
   - Upload folder-н permission шалгах
   - PostgreSQL user permission шалгах

## Deploy хийх

### Production орчинд

1. **Environment variables** ашиглах:
   ```python
   import os
   app.config['SECRET_KEY'] = os.environ.get('SECRET_KEY')
   app.config['SQLALCHEMY_DATABASE_URI'] = os.environ.get('DATABASE_URL')
   ```

2. **Debug mode** унтраах:
   ```python
   app.run(debug=False)
   ```

3. **Static files** serve хийх (nginx/apache)

4. **WSGI** ашиглах (gunicorn/uwsgi)

## Лиценз

Энэ бол сургалтын зорилттой бүтээл. Чөлөөтэй ашиглаж, засварлаж болно.

## Холбоо барих

Хэрэв асуулт, санал байвал бидэнтэй холбоо барина уу.

---

**Тэмдэглэл**: Энэ бол сургалтын төсөл. Production орчинд ашиглахаас өмнө аюулгүй байдлын бүх шаардлагыг хангасан эсэхийг шалгана уу.
# unegui_db
