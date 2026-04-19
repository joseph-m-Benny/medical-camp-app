# Medical Camp Management Application

## Project Description

This is a simple web application designed to manage patient records for medical camps. It allows users to add, search, update, delete, and view patient information. The application is built using Flask, a Python web framework, and uses SQLite for database management.

## Features

*   **Add Patient**: Register new patients with details such as name, age, phone, address, and disease.
*   **Search Patient**: Find patient records by name.
*   **Update Patient**: Modify existing patient details using their unique ID.
*   **Delete Patient**: Remove patient records using their unique ID.
*   **View All Patients**: Display a list of all registered patients.

## Technologies Used

*   **Backend**: Python 3.10.12, Flask 3.1.2, Gunicorn 23.0.0
*   **Database**: SQLite 3
*   **Frontend**: HTML, CSS (Bootstrap 5.3.2 via CDN)

## Setup Instructions

To set up and run this project locally, follow these steps:

### 1. Clone the Repository

```bash
git clone <repository_url>
cd medical-camp-app-main
```

### 2. Create a Virtual Environment

It is recommended to use a virtual environment to manage project dependencies.

```bash
python3 -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

### 3. Install Dependencies

Install the required Python packages using `pip`:

```bash
pip install -r requirements.txt
```

### 4. Initialize the Database

The application uses an SQLite database. The database file `patients.db` will be created in the `instance/` directory. The schema will be initialized automatically when the application starts.

### 5. Run the Application

```bash
flask run --host=0.0.0.0 --port=10000
```

Alternatively, you can run it with Gunicorn (as configured for deployment):

```bash
gunicorn app:app
```
The application will be accessible at `http://localhost:10000`.

## Deployment

The project includes a `Procfile` and `runtime.txt` for deployment on platforms like Render or Heroku.

*   **`Procfile`**: Specifies the command to run the web application using Gunicorn.
    ```
    web: gunicorn app:app
    ```
*   **`runtime.txt`**: Specifies the Python version to be used during deployment.
    ```
    python-3.10.12
    ```

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.

## Author

Manus AI
