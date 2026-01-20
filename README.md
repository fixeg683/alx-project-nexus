# ProDev BEE-Commerce Backend

## 📖 Overview

The **ProDev BEE-Commerce Backend** is a robust system designed to support a comprehensive e-commerce product catalog. This project simulates a real-world development environment, emphasizing scalability, security, and performance.

The backend handles product data management, secure user authentication, and advanced API features such as filtering, sorting, and pagination. It is designed to mimic the challenges backend engineers face in production environments, specifically focusing on optimizing relational database schemas and documenting APIs for seamless frontend integration.

## 🎯 Project Goals

* **CRUD APIs:** Build comprehensive APIs for managing products, categories, and user authentication.
* **Advanced Querying:** Implement robust logic for filtering, sorting, and pagination to ensure efficient product discovery.
* **Database Optimization:** Design a high-performance database schema using PostgreSQL to support seamless and fast queries.

## 🛠 Technologies Used

* **Backend Framework:** [Django](https://www.djangoproject.com/) (Scalable backend architecture)
* **Database:** [PostgreSQL](https://www.postgresql.org/) (Relational database for optimized performance)
* **Authentication:** JWT (JSON Web Tokens for secure auth)
* **Documentation:** [Swagger/OpenAPI](https://swagger.io/) (API documentation and testing)

## ✨ Key Features

### 1. CRUD Operations
* Full **Create, Read, Update, and Delete** capabilities for Products and Categories.
* Secure **User Authentication** and management using JWT.

### 2. API Capabilities
* **Filtering:** Users can filter products by specific categories.
* **Sorting:** Users can sort product lists by price (ascending/descending).
* **Pagination:** Implemented paginated responses to handle large datasets efficiently.

### 3. API Documentation
* Automated documentation generated via **Swagger/OpenAPI**.
* Hosted API docs enable easy testing and consumption by frontend developers.

## 🚀 Getting Started

### Prerequisites
* Python 3.x
* PostgreSQL
* Git

### Installation

1.  **Clone the repository**
    ```bash
    git clone [https://github.com/yourusername/prodev-ecommerce-backend.git](https://github.com/yourusername/prodev-ecommerce-backend.git)
    cd prodev-ecommerce-backend
    ```

2.  **Create and activate a virtual environment**
    ```bash
    python -m venv venv
    # Windows
    venv\Scripts\activate
    # Linux/macOS
    source venv/bin/activate
    ```

3.  **Install dependencies**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Configure Environment Variables**
    Create a `.env` file in the root directory and add your database credentials and secret keys:
    ```env
    DEBUG=True
    SECRET_KEY=your_secret_key
    DB_NAME=your_db_name
    DB_USER=your_db_user
    DB_PASSWORD=your_db_password
    DB_HOST=localhost
    ```

5.  **Run Migrations**
    ```bash
    python manage.py migrate
    ```

6.  **Start the Server**
    ```bash
    python manage.py runserver
    ```

##  workflow Development Workflow

This project follows a structured Git commit workflow to ensure version control quality. Below are examples of the commit standards used:

* `feat: set up Django project with PostgreSQL`
* `feat: implement user authentication with JWT`
* `feat: add product APIs with filtering and pagination`
* `feat: integrate Swagger documentation for API endpoints`
* `perf: optimize database queries with indexing`
* `docs: add API usage instructions in Swagger`

## 🧪 Evaluation Criteria

The project is evaluated based on the following metrics:
1.  **Functionality:** Correct implementation of CRUD, Auth, and advanced query logic.
2.  **Code Quality:** Clean, maintainable code with proper database indexing.
3.  **User Experience:** Comprehensive API documentation and secure authentication.
4.  **Version Control:** Frequent, descriptive commit messages and an organized repo structure.

## 📄 License

This project is part of the ProDev curriculum.