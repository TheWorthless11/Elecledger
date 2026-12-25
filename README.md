# Elecledger

A desktop electricity billing system built with JavaFX and MySQL. It manages customers and their meters, calculates monthly bills and records payments.

## Features

- Sign up and log in
- Add customers, and view or update their details
- Calculate a monthly bill from the units used, meter rent, service charge and taxes
- View bill details, deposit details and reports
- Pay bills

## Built with

- Java 23
- JavaFX 17 (FXML screens)
- MySQL
- Maven

## Setup

1. Install JDK 23 and MySQL.
2. Create a MySQL database named `new_schemalab1`. The app uses these tables:

   | Table | Columns used by the app |
   |---|---|
   | `login` | `meter_no`, `username`, `name`, `password`, `user` |
   | `customer` | `meter_no`, `name`, `address`, `city`, `state`, `email`, `phone` |
   | `bill` | `meter_no`, `month`, `units`, `totalbill`, `status` |
   | `tax` | `cost_per_unit`, `meter_rent`, `service_charge`, `service_tax`, `municipal_tax`, `fixed_tax` |

3. Set your own MySQL user and password in the Java files that contain `DB_PASSWORD`.
4. Open the project in an IDE such as IntelliJ IDEA and run the `Login` class.

## Project structure

- `src/main/java`: controllers and database code
- `src/main/resources`: FXML screens and icons
