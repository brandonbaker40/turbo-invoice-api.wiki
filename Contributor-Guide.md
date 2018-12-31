Turbo Invoice Backend is an invoicing tool for home health staffing agencies. Home health clincians make visits in patients' homes, then submit information regarding those visits to this application so they can get paid by the staffing agency. 

## Prerequisites

To contribute to repo, you must meet the following prerequisites:

1. You've installed [RVM (Ruby Version Manager)](https://rvm.io/rvm/install)
2. You've installed Ruby version `2.5.3`

## Getting Started

### Setting Up the Database

1. `brew install postgresql` — Installs [Postgres](https://www.postgresql.org/).
2. `brew services start postgresql` — Starts Postgres.
3. `createuser -s foo` — Creates database user.
4. `psql` — Logs into Postgres instance.
5. `CREATE DATABASE turbo_invoice_backend_development;` — Creates development database.
6. `\q` — Logs out of Postgres.

### Setting Up the Repo

1. Clone the repo. `git clone git@github.com:brandonbaker40/turbo_invoice_backend.git`
2. Enter the directory. `cd turbo_invoice_backend`
3. `bundle` — Installs dependencies.
4. `rails db:migrate` — Run migrations. See [Active Record Migrations](https://edgeguides.rubyonrails.org/active_record_migrations.html) for more info.
5. `rake db:seed` - Seed the app. 

### Running the App

1. Enter the repo directory. `cd turbo_invoice_backend`
2. `rails s` — Initializes the app.