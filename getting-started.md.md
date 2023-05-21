# Getting Started

This guide will walk you through the initial setup steps required to get started with the NodeJS_Reddit_TipBot. Before you can use the tip bot, you'll need to perform the following steps:

1. Installation

   - Clone the NodeJS_Reddit_TipBot repository to your local machine:
   
     ```
     git clone https://github.com/Stellar-Cannacoin/NodeJS_Reddit_TipBot.git
     ```
   
   - Install the necessary dependencies by running the following command:
   
     ```
     npm install
     ```

2. Configuration

   - Rename the `config.example.json` file to `config.json`.
   
   - Open the `config.json` file and update the following configuration parameters:
   
     - `reddit`:
       - `username`: Your Reddit username.
       - `password`: Your Reddit account password.
       - `client_id`: The client ID for your Reddit application. See [Reddit Account Setup](#reddit-account-setup) for instructions on obtaining a client ID.
       - `client_secret`: The client secret for your Reddit application. See [Reddit Account Setup](#reddit-account-setup) for instructions on obtaining a client secret.
       - `user_agent`: A descriptive user agent string for your Reddit application.
     
     - `tipbot`:
       - `subreddit`: The subreddit where the tip bot will be active.
       - `minimum_tip_amount`: The minimum amount of CannaCoin that can be tipped.
       - `auto_job_interval`: The interval (in milliseconds) at which the tip bot will perform auto jobs, such as distributing CannaCoin based on karma.
     
     - `stellar` (if applicable):
       - `horizon`: The URL of the Stellar Horizon server.
       - `issuer_public_key`: The public key of the Stellar account used for issuing CannaCoin.
       - `distribution_account_secret`: The secret key of the Stellar account used for distributing CannaCoin.
     
   - Save the `config.json` file.
   
3. Reddit Account Setup

   - Register a Reddit account if you don't already have one.
   
   - Create a new Reddit application by following these steps:
   
     - Go to the [Reddit App Preferences](https://www.reddit.com/prefs/apps) page.
     
     - Scroll down to the "Developed Applications" section and click on the "Create App" or "Create Another App" button.
     
     - Fill in the required fields, such as name, description, and redirect URI (e.g., `http://localhost:3000/auth/reddit/callback`).
     
     - Choose the appropriate application type (e.g., "Web app" or "Installed app").
     
     - Click the "Create App" button to create your Reddit application.
     
     - Once created, you'll find the client ID and client secret for your application. Make note of these values as they will be needed in the `config.json` file.
   
4. Usage

   - Refer to the [Usage](usage.md) guide for information on the available commands and how to use them.
   
Congratulations! You have completed the initial setup for the NodeJS_Reddit_TipBot. You are now ready to start tipping CannaCoin on Reddit.
