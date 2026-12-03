# Aura Pro — Privacy Policy

**Effective Date:** December 1, 2026  
**Publisher:** M. Faheem Khan  
**Official Website:** https://www.auraproapp.com  
**Contact:** support@auraproapp.com

## 1. Privacy-First Local Architecture
Aura Pro is a standalone desktop application for Windows 10 and 11. It requires no user account, contains no analytics SDKs or advertising networks, and **never transmits your hardware readings, running process list, wallpapers, or personal files** to any developer server.

## 2. Data Stored Locally on Your PC
Your preferences (`aura-settings.json`), min/max sensor records, weather cache, Mini window coordinates, imported wallpapers, local activation token (`aura-license.json`), and rolling diagnostic logs are stored exclusively on your device inside `%APPDATA%\aura-monitor-pro`. Deleting that folder permanently erases all local app data.

## 3. Optional Weather Lookups (Open-Meteo)
When the Weather widget is active or you search for a city, Aura Pro sends only the city name or latitude/longitude coordinates over HTTPS to the public Open-Meteo API (`geocoding-api.open-meteo.com` and `api.open-meteo.com`). No device IDs, usernames, or PC specs are attached to weather requests.

## 4. Pro License Verification & Checkout (Polar)
- **Free Tier:** Makes zero licensing network connections.
- **Pro Activation:** When you activate or deactivate an online license key, Aura Pro sends your license key, our public Polar organization ID, your PC hostname label, and a one-way SHA-256 hashed 8-character Device ID over HTTPS to `api.polar.sh` solely to manage your 2-PC activation count.
- **Payments:** Checkout, billing details, and tax compliance are handled directly by **Polar Software, Inc.** as Merchant of Record under Polar's Privacy Policy (`https://polar.sh/legal/privacy`). We never see or store your full payment card details.

## 5. Website & Distribution Infrastructure
Our official website (`https://www.auraproapp.com`) sets zero tracking cookies and runs no third-party ad or analytics scripts. Microsoft Store (signed app delivery), Cloudflare Pages (web hosting), and GitHub Releases (standalone binary delivery) process standard HTTP connection metadata such as IP addresses for security and CDN delivery under their respective privacy policies.

## 6. Contact
For privacy inquiries, email **support@auraproapp.com**.
