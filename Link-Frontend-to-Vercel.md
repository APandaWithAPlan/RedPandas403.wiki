## Deploying Frontend Folder to Vercel

# Prerequisites

    Ensure that you have [Node.js](https://nodejs.org/) installed.
    Install Vercel CLI by running:

    `npm i -g vercel`

##  Step 1: Navigate to the ./frontend Directory

    `cd ./frontend`


## Step 2: Connect to Vercel

    Login to Vercel

    `vercel login`

    Follow the prompts to authenticate your account.

# Initialize the Project
In the ./frontend directory, initialize the project with Vercel by running:

    `vercel init`

    You can follow the prompts to set up the project name, framework, and any additional configurations.

# Set up Environment Variables
    After setting up a Supabase account, add the required environment variables to Vercel by going to the Vercel Dashboard and navigating to your project’s settings under Environment Variables.

## Step 3: Deploy to Vercel

    Deploy
    Once everything is set up, deploy your project by running:

    `vercel deploy`

    This command will push your ./frontend directory to Vercel and provide you with a deployment URL.
