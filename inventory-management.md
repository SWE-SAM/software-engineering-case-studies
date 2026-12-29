# Inventory management system

A collaborative software project developing a Laravel-based inventory web prototype for a sample multi-branch retailer.

## What the application addresses
The team brought together product and category management, branch-level inventory, order processing and role-based access in a common interface. The stack included Laravel 11, PHP, MySQL, Bootstrap, JavaScript, Spatie Permission and FPDF.

## My contribution
I worked on dashboard and invoice-related features. The original project record credits me with those workstreams. Other team members contributed authentication, product management, styling, branch operations and order/user workflows.

## Engineering considerations
Separating controllers, models and views supports maintainability. An invoice should draw only from the requested order, and role-sensitive operations need server-side authorization. Test data should be synthetic and configuration should remain outside version control.

This is a retrospective case study, not a deployed production service or redistribution of team source.
