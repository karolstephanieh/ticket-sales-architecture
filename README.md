# ticket-sales-architecture
Coderbyte

# High-Concurrency Ticket Sales System

## Overview

This project presents a software architecture proposal for a ticket sales system designed to handle a large number of simultaneous users during high-demand events.

The main goal is to ensure that the system can handle high traffic, maintain a fair queue, and prevent tickets from being sold more than once.

## Architecture

<img width="1614" height="880" alt="ticket_sales" src="https://github.com/user-attachments/assets/f3d05bbf-b567-488f-96d9-ddbee57e9aee" />


## Main Ideas

- **Virtual Waiting Room:** Organizes users in a FIFO queue based on their arrival time.
- **Admission Controller:** Controls how many users can access the sales system at a time.
- **Inventory Service:** Ensures that tickets are only reserved when they are available.
- **Database Transactions:** Prevent multiple users from purchasing the same ticket.
- **Message Broker:** Handles asynchronous communication between services.
- **Payment Service:** Processes payments and avoids duplicate transactions.
- **Ticket Service:** Generates tickets after payment confirmation.

## How It Works

Users first enter the virtual waiting room, where their positions are assigned based on server-side arrival order.

They are gradually allowed into the sales platform according to system capacity.

When a user selects a ticket, the inventory service checks availability and creates a temporary reservation.

After payment confirmation, the ticket is generated. If payment fails or the reservation expires, the ticket becomes available again.

The idea is to provide a fair and reliable purchasing process, even during periods of extremely high demand.
