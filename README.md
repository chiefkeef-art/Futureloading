# Futureloading
Going to give this my all to achieve greatness
# Clubhouse Sports Grille Website

## Description

This project is a redesigned website for The Clubhouse Sports Grille, a family-owned restaurant with locations in Monroe and West Chester, Ohio. Customers can find hours, browse the menu and check specials quickly from any device. It is useful because the current menu is posted as images, which are hard to read on a phone and can't be searched.

*This is a student project, not the restaurant's official website.*

## Project Goals

- Help customers find hours, directions and phone numbers in seconds
- Make the menu searchable and easy to read on a phone
- Let staff update the menu and specials without editing code
- Keep front-end and back-end responsibilities separate

## Front-End Plan

- **Technologies:** Blazor, HTML and CSS
- **Home page:** welcome message, current specials and links to each location
- **Locations page:** address, hours, and tap-to-call phone number for each restaurant
- **Menu page:** category filters and a search box
- **Specials page:** happy hour and weekday lunch specials
- **Contact form:** required fields with clear error messages
- **Design:** responsive layout, readable colors and full keyboard navigation

## Back-End Plan

- **Technologies:** ASP.NET Core Web API, C# and a SQL database
- **Data:** locations, hours, menu items, specials and contact messages
- **API endpoints:**
  - `GET /api/locations` returns addresses and hours
  - `GET /api/menu` returns menu items, with an optional category filter
  - `GET /api/specials` returns current specials
  - `POST /api/contact` validates and saves a message
  - `PUT /api/menu/{id}` updates a menu item (staff only)
- **Security:** staff login for updates, and server-side validation of all input
- **Error handling:** clear status codes and messages when a request fails
