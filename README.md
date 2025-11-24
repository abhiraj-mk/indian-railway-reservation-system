Railway Ticket Reservation System

📌 Project Overview
This Railway Ticket Reservation System is built using Python and SQLite, designed to understand how real-world ticketing platforms function behind the scenes. The project covers essential operations like checking trains, booking seats, saving user data, and updating availability. I aimed to keep everything straightforward so the program remains easy to understand and perfect for academic submission.

🚆 Features of the System
The system focuses on the fundamental components of a reservation workflow:

View Available Trains

Displays complete train details, such as:

Train number

Train name

Route (Source → Destination)

Seats left

Price per seat

Book Tickets

Passengers can reserve seats by:

Entering their name

Selecting the train number

Providing number of seats
The program verifies seat availability, calculates fare, records the booking, and automatically deducts seats.

Show All Bookings

Lists every confirmed reservation including:

Ticket ID

Passenger name

Train number

Seats booked

Total fare paid

Cancel Tickets

Tickets can be cancelled using their Ticket ID, and the system restores the seats back to the respective train.

🛠 Technologies Used
• Python 3 — Program logic
• SQLite — Local database management
• Terminal/Console — Interface

The system uses simple and lightweight tools, making it easy to run on almost any machine.

▶ How to Run the Program

Ensure Python is installed.

Download or extract the project folder.

Open a terminal inside the folder.

Run the script using:

python main.py


The railway.db file will be created automatically—no extra configuration needed.

📁 Project Structure

Railway-Reservation-System/
│── main.py
│── railway.db (auto-generated)
│── README.md
└── Project_Report.pdf / .docx


📊 Database Layout

trains table

train_no

name

source

destination

seats

fare

bookings table

ticket_id (auto-increment)

passenger

train_no

seats_booked

total_fare

🌟 Why I Built This Project
I chose this topic to gain practical knowledge of how booking engines work internally. Developing this system helped me understand:

How Python communicates with a database

How seat updates and cancellations are handled

How to organize clear, reusable functions

How to create a beginner-level yet complete software project

💡 Future Enhancements
Later versions could include:

Detailed train schedules

Multiple seat categories (Sleeper/AC)

Ticket receipt or PDF generation

User accounts and login

PNR-style tracking

👤 Author
Abhiraj Sinha
Student – VIT Bhopal University

If you want, I can also create a more formal academic description, a compact résumé-ready summary, or a professional GitHub README version.
