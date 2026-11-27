# Cloud Sync Setup

Welcome to the EHSAAN PLAY Cloud Synchronization Guide.

EHSAAN PLAY follows a Local-First Architecture with Optional Cloud Synchronization. Your personal movie and television library works locally by default, without requiring account registration or a cloud database.

If you want to access your personal library across multiple devices, you can connect your own Supabase project using the Bring Your Own Database (BYOD) approach.

This guide explains how to configure Supabase, initialize your database, register your account, activate synchronization, and troubleshoot common problems.

---

# 1. Understanding Cloud Synchronization

EHSAAN PLAY uses your own Supabase PostgreSQL database to synchronize personal library information across devices.

You control your database, credentials, and personal account.

## Why Use Supabase?

Cloud synchronization provides several benefits:

- Access your personal library across multiple devices.
- Synchronize your Watchlist and watched status.
- Maintain episode and season progress.
- Synchronize personal ratings and notes.
- Synchronize custom lists and relevant library preferences.
- Maintain a personal database instead of relying on a shared EHSAAN PLAY database.

## Local-First vs Cloud Synchronization

**Without Cloud Synchronization**

- Your library remains stored locally in your browser or device.
- No account registration is required.
- No Supabase configuration is necessary.
- You can continue using the application independently.

**With Cloud Synchronization**

- Your personal library metadata is synchronized through your Supabase project.
- Account registration and authentication are required.
- Multiple devices can access the same personal library.
- Your database uses Supabase Row Level Security (RLS) to protect user data.

IMPORTANT: Connecting Supabase alone does not activate personal cloud synchronization. You must also configure the database and register and sign in to your EHSAAN PLAY account.

---

# 2. What You Need Before Starting

Before configuring cloud synchronization, prepare the following:

1. An active internet connection.
2. A Supabase account.
3. Your own Supabase project.
4. Supabase Project URL.
5. Supabase Publishable Key (or legacy anon public key where supported).
6. Access to the official EHSAAN PLAY SQL setup script.
7. A valid email address for account registration.

You do not need to purchase a separate EHSAAN PLAY cloud subscription.

Create your Supabase account here:

https://supabase.com/

---

# 3. Cloud Synchronization Activation

The complete activation process consists of six steps.

## Step 1 – Create Your Supabase Project

First, create a personal Supabase project.

1. Open the official Supabase Dashboard.

https://supabase.com/dashboard

2. Sign in or create a Supabase account.
3. Select New Project.
4. Enter your project name.
5. Set a database password.
6. Select a suitable server region.
7. Create your project.
8. Wait until the project finishes provisioning.

Once your project is ready, keep the Supabase Dashboard open.

Your personal database is now created.

---

## Step 2 – Connect Supabase to EHSAAN PLAY

Now connect your Supabase project to the application.

### Open Connection Settings

1. Open EHSAAN PLAY.
2. Navigate to Settings.
3. Open Cloud Database & Sync.
4. Locate the Supabase connection settings.

### Retrieve Your Supabase Credentials

1. Return to your Supabase Dashboard.
2. Open Project Settings.
3. Navigate to API Keys.
4. Locate the project credentials.

Copy the following information:

**Project URL**

Your Supabase project's unique URL.

**Publishable Key**

Your project's public client key.

Return to EHSAAN PLAY and enter both values into their respective fields.

### Test Your Connection

1. Enter your Project URL.
2. Enter your Publishable Key.
3. Select the connection test option.
4. Check the connection result.
5. Save your connection settings.

IMPORTANT SECURITY NOTICE:

Use your Supabase Publishable Key or legacy anon public key where supported.

NEVER enter your Supabase service_role key or secret key into the browser application. These credentials provide privileged database access and must remain private.

---

## Step 3 – Configure the EHSAAN PLAY Database

Connecting Supabase does not automatically create the database tables required by EHSAAN PLAY.

You must initialize the database using the official application SQL setup script.

### Locate the SQL Setup Script

1. Open the official EHSAAN PLAY GitHub repository.
2. Locate the SQL setup script corresponding to your installed application version.
3. Copy the complete SQL script.

Official repository:

https://github.com/ehsaanullah0/ehsaanplay

### Execute the SQL Script

1. Open your Supabase Dashboard.
2. Navigate to SQL Editor.
3. Create a new query.
4. Paste the complete EHSAAN PLAY SQL setup script.
5. Select Run.
6. Wait for execution to finish.
7. Confirm that the SQL execution completes successfully.

IMPORTANT:

- Always use the official EHSAAN PLAY database schema.
- Use a schema compatible with your installed application version.
- Do not manually rename or remove required database tables.
- Ensure that the required Row Level Security policies are created successfully.
- Never execute an unrelated or outdated SQL script.

Your database structure is now initialized.

---

## Step 4 – Verify Database Setup

Before creating your account, verify that the required database structure is configured correctly.

1. Return to EHSAAN PLAY.
2. Navigate to Settings → Cloud Database & Sync.
3. Locate Verify Database Setup.
4. Run the verification.
5. Wait while the application checks the required database structure and configuration.

### Successful Verification

If verification succeeds, you can proceed to account registration.

### Failed Verification

If verification fails:

- Check whether the SQL script executed successfully.
- Confirm that the database schema matches your application version.
- Verify that required tables and columns exist.
- Check that the required RLS policies are configured.

Resolve the reported setup problems before continuing.

---

## Step 5 – Register Your EHSAAN PLAY Account

After connecting Supabase and successfully verifying the database, register your personal account.

1. Open Settings → Cloud Database & Sync.
2. Locate the account registration section.
3. Select Register / Create Account.
4. Enter your personal email address.
5. Create a secure password that meets the application's requirements.
6. Submit the registration form.

### Email Verification

If email confirmation is enabled in your Supabase project:

1. Open your email inbox.
2. Find the Supabase confirmation email.
3. Open the verification message.
4. Select the confirmation link.
5. Return to EHSAAN PLAY.

If the confirmation email does not arrive, check your Spam or Junk folder.

Your account is now registered.

---

## Step 6 – Sign In & Activate Cloud Sync

The final step is to authenticate your personal account.

1. Return to EHSAAN PLAY.
2. Open Settings → Cloud Database & Sync.
3. Switch to Sign In.
4. Enter your registered email address.
5. Enter your password.
6. Submit the login form.
7. Wait for authentication and synchronization initialization.

Once authentication and synchronization initialize successfully, your personal library can synchronize through your Supabase database.

Your cloud synchronization setup is now ready!

---

# 4. Synchronizing Across Multiple Devices

One of the main advantages of Supabase integration is the ability to access your personal library across different devices.

For example, you can use EHSAAN PLAY on your laptop and phone while maintaining the same personal library.

### Connecting Another Device

1. Open EHSAAN PLAY on your second device.
2. Navigate to Settings → Cloud Database & Sync.
3. Enter the same Supabase Project URL.
4. Enter the same Supabase Publishable Key.
5. Save your connection settings.
6. Complete database verification if required.
7. Sign in using the same EHSAAN PLAY account.
8. Allow synchronization to initialize.

Your authenticated devices can now synchronize their personal library metadata through the same Supabase project.

### Example Setup

**Device A**

Your Laptop

↓

**Your Personal Supabase Database**

↓

**Device B**

Your Android Phone

Both devices use the same Supabase project and authenticated EHSAAN PLAY account.

IMPORTANT: Movie posters and backdrops are handled separately through TMDB artwork retrieval and browser caching. Another device may need to retrieve its own artwork rather than downloading the artwork cache from your first device.

---

# 5. Understanding What Gets Synchronized

EHSAAN PLAY uses a lightweight, metadata-only synchronization approach.

Your personal library information is synchronized without uploading the entire artwork collection.

### Synchronized Information

- Movie and television series library entries.
- Watchlist.
- Watched status.
- Season and episode progress.
- Personal ratings.
- Personal notes.
- Custom lists.
- Relevant library preferences.

### Artwork Handling

Movie posters and backdrops are handled independently through TMDB and browser artwork caching.

Artwork image blobs are not uploaded as part of the library synchronization payload.

This keeps synchronization focused on personal library information rather than large image files.

---

# 6. Understanding Data Storage & Security

EHSAAN PLAY gives users control over their personal database and authentication.

### Personal Database

Your Supabase project is your own database.

Your personal library metadata is synchronized through your configured project rather than a shared EHSAAN PLAY database.

### Account Authentication

Database connection and account authentication are separate steps.

Connecting Supabase establishes the database connection.

Registering and signing in establishes your personal authenticated session.

### Row Level Security (RLS)

Supabase Row Level Security protects personal user data by restricting database access according to the authenticated account.

Required RLS policies must be configured correctly for secure synchronization.

### Data Storage Overview

**Personal Library Information**

Stored locally and synchronized through your Supabase database when cloud sync is active.

**Movie Posters & Backdrops**

Retrieved through TMDB and handled through browser artwork caching.

**Account Authentication**

Handled through your configured Supabase project.

**Artwork Image Files**

Not uploaded as library synchronization payloads.

IMPORTANT: Never share your Supabase secret key or service_role key. Keep your database security policies enabled.

---

# 7. Troubleshooting Common Problems

This section covers common errors encountered during Supabase configuration and cloud synchronization.

## Invalid Login Credentials

**Possible Cause:**

The email address or password is incorrect, or the account has not been confirmed.

**Solution:**

1. Verify your registered email address.
2. Check your password.
3. Confirm your email if verification is enabled.
4. Try signing in again.

## Email Not Confirmed

**Possible Cause:**

Supabase requires email verification before allowing authentication.

**Solution:**

1. Open your email inbox.
2. Find the Supabase signup confirmation message.
3. Open the confirmation link.
4. Return to EHSAAN PLAY.
5. Sign in again.

Also check your Spam or Junk folder.

## Database Verification Failed

**Possible Cause:**

Required database tables, columns, policies, or other schema elements are missing or incorrectly configured.

**Solution:**

1. Open your Supabase SQL Editor.
2. Check whether the official EHSAAN PLAY SQL script executed successfully.
3. Verify that the schema matches your installed application version.
4. Review the database verification result.
5. Correct missing configuration requirements.
6. Run database verification again.

## Permission Denied / RLS Policy Violation

**Possible Cause:**

The required database security policies may be missing, incorrectly configured, or rejecting the current authenticated user's access.

**Solution:**

1. Open your Supabase Dashboard.
2. Navigate to Database → Tables.
3. Check that RLS is enabled on the required user-data tables.
4. Verify that the official EHSAAN PLAY RLS policies have been installed.
5. Confirm that you are signed in using the intended account.

Do not resolve RLS errors by disabling database security or granting unrestricted access.

## Supabase Connection Failed

**Possible Cause:**

Incorrect project credentials, network connectivity problems, or an unavailable or paused Supabase project.

**Solution:**

1. Verify your Project URL.
2. Verify your Publishable Key.
3. Check your internet connection.
4. Check your Supabase project status.
5. Retry the connection test.

## User Already Registered

**Possible Cause:**

An account with the provided email address already exists in your Supabase project.

**Solution:**

Switch from Register to Sign In and use your existing account.

## Cloud Sync Is Not Updating

**Possible Cause:**

Authentication, database configuration, network connectivity, or synchronization initialization may be incomplete.

**Solution:**

1. Check your authentication status.
2. Confirm that database verification succeeds.
3. Check your Supabase project availability.
4. Inspect application synchronization errors.
5. Retry synchronization after resolving the underlying problem.

---

# 8. Important Recommendations

For a reliable cloud synchronization experience, follow these recommendations:

1. Keep your Supabase credentials private.
2. Never expose your service_role key or secret key in the application.
3. Always use the official EHSAAN PLAY SQL schema.
4. Use a database schema compatible with your installed application version.
5. Keep Row Level Security enabled.
6. Use the same Supabase project across your devices.
7. Sign in using the same EHSAAN PLAY account on every device.
8. Maintain a local JSON backup before making major database changes.
9. Avoid deleting your local library while troubleshooting synchronization problems.

---

# 9. Useful Resources

**Official EHSAAN PLAY Repository**

https://github.com/ehsaanullah0/ehsaanplay

**Supabase Dashboard**

https://supabase.com/dashboard

**Supabase Official Website**

https://supabase.com/

**Cloud Sync Video Walkthrough**

https://docs.google.com/videos/d/19Pf4ygSsrRM0vZKS1dHJrNRzNFZZ9_7SERHWRFxTJ-I/play?usp=sharing

**Report a Bug**

https://github.com/ehsaanullah0/ehsaanplay/issues

**Official Cloud Sync Activation Guide**

https://github.com/ehsaanullah0/ehsaanplay/blob/main/CLOUD_SYNC_ACTIVATION_GUIDE.md

---

# You're All Set!

You have now completed the EHSAAN PLAY cloud synchronization setup.

Your personal database is connected, your account is authenticated, and your library can be synchronized across your devices.

Remember:

- Your database belongs to you.
- Your account is under your control.
- Your personal library works locally by default.
- Cloud synchronization remains optional.

**EHSAAN PLAY**

Your watchlist. Your taste. Your space.