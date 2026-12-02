# DealerServicerSystem

B2B platform for managing dealership vehicle inventory and the photo-servicing workflow.

**Status:** In use at 12 dealerships (~50 users)<br>
**Source:** Private

## Overview

Dealerships manage inventory feeds, vehicle photography, and listing updates across several vendors. This platform brings inventory and the photo-servicing workflow into one system and automates the data entry between them. The design draws on three years of working with dealerships in a client solutions role.

## Features

- **Inventory ingestion:** scheduled SFTP feed ingestion with field mapping and VIN validation
- **Photo-servicing workflow:** status tracking for each vehicle from "needs photos" to "listed"
- **AI automation:** Claude API integration for repetitive listing and servicing tasks
- **Access control:** multi-dealer accounts with role-based access for dealership staff and service teams

## Tech

Python, Django, Django REST Framework, React (Vite), Claude API, SFTP (paramiko)

## Screenshots

To be added.
