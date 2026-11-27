# Getting Started with EHSAAN PLAY

Welcome to EHSAAN PLAY!

EHSAAN PLAY is a local-first personal media library designed to help you discover, organize, manage, and keep track of your favourite movies and television series.

This guide introduces the application, explains how to get started, and walks you through its basic functionality.

---

## 1. Access EHSAAN PLAY

You can access EHSAAN PLAY through the web application or its Android application.

### Web Application

The web application is the recommended way to experience EHSAAN PLAY.

Open the application:

https://ehsaanplay.ai.studio/

### Android Application

An Android APK is available through the official GitHub Releases page.

Download the latest release:

https://github.com/ehsaanullah0/ehsaanplay/releases

NOTE: The Android application is currently in beta and may contain bugs. The web application is recommended for a smoother experience.

---

## 2. Understanding the Local-First Approach

EHSAAN PLAY follows a local-first architecture.

This means you can use the application without creating an account or connecting a cloud database.

When using the application locally:

- Your personal library works on your device.
- Account registration is not mandatory.
- Cloud synchronization is optional.
- You can manage your collection without configuring Supabase.

Your personal library does not depend on activating cloud synchronization.

---

## 3. Explore the Application

After opening EHSAAN PLAY, you can explore its media-library features.

### Discover Movies and TV Shows

Explore movie and television information and build your personal collection.

### Manage Your Library

Keep your movie and television collection organized in one place.

### Watchlist

Maintain a collection of titles you want to watch later.

### Favourites

Keep your favourite movies and television titles together.

### Custom Shelves

Create personalized shelves to organize your media collection according to your preferences.

### Personal Lists

Create and manage custom lists for different categories and interests.

### Ratings and Viewing Progress

Maintain personal ratings and track your viewing progress.

---

## 4. Understanding Your Data

EHSAAN PLAY separates personal library information from externally provided movie artwork.

Your library metadata is managed separately from posters and backdrops retrieved through external services.

This approach helps keep your personal collection lightweight without unnecessarily storing large artwork files.

Movie and television information and artwork are provided through third-party services, including TMDB.

---

## 5. Optional Cloud Synchronization

Want to access your personal library across multiple devices?

EHSAAN PLAY supports optional cloud synchronization through your own Supabase project.

With cloud synchronization, you can connect multiple devices to the same personal database and account.

### What You Need

- A Supabase account.
- Your own Supabase project.
- Supabase Project URL.
- Supabase Publishable Key.
- A configured EHSAAN PLAY database.
- A registered account for authentication.

### Activation Process

1. Create a Supabase project.
2. Connect your project to EHSAAN PLAY.
3. Configure the required database schema.
4. Verify the database configuration.
5. Register your personal account.
6. Sign in to activate synchronization.

For detailed instructions, follow the Cloud Sync Activation Guide:

https://github.com/ehsaanullah0/ehsaanplay/blob/main/CLOUD_SYNC_ACTIVATION_GUIDE.md

IMPORTANT: Cloud synchronization is optional. You can continue using EHSAAN PLAY without completing this process.

---

## 6. Updating EHSAAN PLAY

To get the latest improvements, bug fixes, and features, periodically check the official GitHub Releases page.

Official releases:

https://github.com/ehsaanullah0/ehsaanplay/releases

Before updating, review the release notes to understand the changes included in the new version.

---

## 7. Need Help?

If you encounter a problem while using EHSAAN PLAY, you can use the following resources.

### Bug Reports

Report application bugs and unexpected behaviour:

https://github.com/ehsaanullah0/ehsaanplay/issues

### Source Code

Explore the project's source code and development:

https://github.com/ehsaanullah0/ehsaanplay

### Cloud Synchronization

Find setup instructions and solutions for synchronization problems:

https://github.com/ehsaanullah0/ehsaanplay/blob/main/CLOUD_SYNC_ACTIVATION_GUIDE.md

When reporting a bug, please include:

- The affected section of the application.
- A clear description of the problem.
- Screenshots, if available.
- Whether the problem occurs consistently.

---

## You're Ready!

You are now ready to explore EHSAAN PLAY and start building your personal media library.

No mandatory account. No required cloud subscription. Just your personal library, organized your way.

**EHSAAN PLAY**

Your watchlist. Your taste. Your space.