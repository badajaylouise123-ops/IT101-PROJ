# Angel's Burger: Self-Service Kiosk and Single-Employee Order Management System

IT101 – Human-Computer Interaction | Final Project

## Project Overview

A web-based ordering and point-of-sale (POS) system designed to help a single employee manage customer orders, payments, inventory, and daily sales. The interface applies HCI principles through clear navigation, visual menus, readable labels, and real-time order feedback.

## Features

- Self-service ordering, cart, and queue board
- Staff and owner login
- Order processing and payment recording
- Automatic ingredient deductions and low-stock alerts
- Menu, staff, and shift management
- Sales analytics and Excel (.xlsx) reports
- JSON data backup and restoration

## How It Works

The complete application runs in a single `index.html` file. It uses JSON sample data and browser localStorage to save orders, inventory, and sales. No MySQL, XAMPP, or backend server is required.

1. Open **Order** to place an order.
2. Open **Staff** to record payment and update the order status.
3. Open **Queue board** to monitor order progress.
4. Hold the store logo for three seconds on the ordering or queue screen to return to the homepage.

For a complete demonstration, open all three screens in separate tabs of the same browser.

## Demo Accounts

| Role | Username | Password |
| --- | --- | --- |
| Owner | `owner` | `Owner@1234` |
| Employee | `employee1` | `Employee@1234` |
| Employee | `employee2` | `Employee@1234` |

## Technologies Used

React, Vite, Tailwind CSS, JavaScript, JSON, localStorage, ExcelJS, and GitHub Pages.

## Deployment

Upload the prepared `index.html` to the GitHub repository root. In **Settings > Pages**, select the `main` branch and `/ (root)`.

**Note:** Data is stored in the current browser and does not synchronize across devices. Login and payments are simulations for academic purposes. The standalone HTML is the compiled application; the editable React source is separate.

## Group Members

- Jay Louise Dale L. Bada
- Stephen Niño Roldan
- Kent Harvy Saavedra
- Jan Erika P. Gemillo
- Zion Chyne Andit

## Project Links

- [GitHub Repository](https://github.com/badajaylouise123-ops/IT101-PROJ)
- [Live Application](https://badajaylouise123-ops.github.io/IT101-PROJ/)

This project is for academic demonstration and is not an official Angel's Burger application.
