## Installation

To run the Transaction Manager application locally, follow these steps:

1. Clone the repository:

   ```shell
   $ git clone https://github.com/your-username/transaction-manager.git
   $ cd transaction-manager
   ```

2. Create a virtual environment:

   ```shell
   $ python3 -m venv env
   $ source env/bin/activate
   ```

3. Install the required dependencies:

   ```shell
   $ pip install -r requirements.txt
   ```

4. Set up the database:

   ```shell
   $ python manage.py migrate
   ```

5. Create a superuser (admin account):

   ```shell
   $ python manage.py createsuperuser
   ```

6. Start the development server:

   ```shell
   $ python manage.py runserver
   ```

7. Access the application by visiting `http://localhost:8000` in your web browser.
