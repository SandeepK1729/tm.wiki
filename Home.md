# Welcome to the Transaction Manager wiki!

Transaction Manager is a web application developed using Django, HTML, Bootstrap, jQuery, Jinja, and SQLite. It is designed to help maintain and track transactions of a group of people on a duration basis. Each member of the group can add transactions for others but not for themselves.

## Features

- User registration and authentication
- User roles: admin and member
- Group admin can manage groups and members
- Members can view transactions of the group
- Members can add transactions for others (excluding themselves)
- Special type of member named Group savings maintainer will be able to add money to savings account
- Except maintainer, others will able to witness the transactions from savings
- Transactions are categorized by duration (e.g., daily, weekly, monthly)
- Transaction details include date, description, amount, and payer
- Dashboard with an overview of transactions
- Search functionality for transactions
- Responsive design using Bootstrap
