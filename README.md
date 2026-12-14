# Agri — Agriculture Marketplace

Agri is a web application designed to support the buying and selling of agricultural products. It explores how digital platforms can make agricultural products easier to discover and connect buyers with sellers.

The project aims to contribute to a more accessible agricultural marketplace by bringing product discovery and online commerce into one platform.

**Live Demo:** [https://agri-rho.vercel.app](https://agri-rho.vercel.app)

---

## Project Overview

Agriculture plays an important role in economic development, particularly in emerging markets. However, connecting agricultural producers with potential buyers can be challenging.

Agri explores a digital approach to this challenge by providing an online environment for agricultural product commerce.

## Technology Stack

The project uses the following technologies and dependencies:

- **Backend:** Python, Django 5
- **Authentication:** Django Allauth
- **Database support:** PostgreSQL
- **Image processing:** Pillow
- **Web server:** Gunicorn
- **Environment configuration:** Python Dotenv

## Getting Started

Follow these steps to run the project locally.

### 1. Clone the repository

```bash
git clone https://github.com/JessesCUkaegbu/agri.git
cd agri
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**macOS / Linux**
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Configure the environment variables required by the Django project before running it. Keep sensitive credentials in your local environment and never commit them to GitHub.

### 5. Apply database migrations

```bash
python manage.py migrate
```

### 6. Start the development server

```bash
python manage.py runserver
```

Open the application at:

`http://127.0.0.1:8000/`

## Project Structure

The repository is organized around the Django application and its supporting components.

| Directory / File | Purpose |
|---|---|
| `agriApp/` | Main application |
| `agriProject/` | Django project configuration |
| `userauths/` | User authentication components |
| `media/` | Uploaded media |
| `staticfiles/` | Static assets |
| `manage.py` | Django management utility |
| `requirements.txt` | Python dependencies |

## Project Goals

- Explore digital solutions for agricultural commerce.
- Improve the online discovery of agricultural products.
- Provide a foundation for connecting buyers and sellers.
- Apply backend development and web application engineering to a practical business problem.

## Future Improvements

Potential areas for further development include:

- Improved product discovery and filtering.
- Enhanced seller and buyer experiences.
- Product availability management.
- Responsive user interface improvements.
- Better deployment, testing, and application security.

## Author

**Jesses C. Ukaegbu**

Software Engineer | Backend & Full-Stack Development

- GitHub: [JessesCUkaegbu](https://github.com/JessesCUkaegbu)
- LinkedIn: [Jesses C. Ukaegbu](https://www.linkedin.com/in/jesses-c-ukaegbu-98b1bb198/)

---

*Built as an exploration of how software can support agricultural commerce and create practical digital opportunities.*
