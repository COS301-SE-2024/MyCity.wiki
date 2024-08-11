# Technical Installation Manual

## Introduction

This manual provides detailed instructions for setting up and running the frontend of the application. The system is built using React with Next.js and utilizes Tailwind CSS for styling. To ensure a smooth setup, you will need to install and configure several tools and dependencies. The instructions are tailored for both Windows (using WSL) and Unix-based systems.

> [!Important]
> Clone the repository into WSL. Running the following commands in Windows might lead to problems.
> 
> Don't have WSL installed? Check out [How to install WSL](https://learn.microsoft.com/en-us/windows/wsl/install)


## Prerequisites

Before proceeding with the installation, ensure that the following software and tools are installed:

1. **Node.js (version 20.x)**
2. **npm (version 10.x)**

### Installing Prerequisites
#### Node.js and npm

#### 1. Working directory setup:
Open a terminal in your IDE and set frontend folder as the current working directory (if you have not already done so):
```
cd frontend
```

#### 2. Install Node.js (skip if already installed)
* To check if it is installed run the following command:
 ```
  node -v
 ```

Steps to install

```
# installs nvm (Node Version Manager)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# download and install Node.js
nvm install 20

# verifies the right Node.js version is in the environment
node -v # should print `v20.13.1`

# verifies the right NPM version is in the environment
npm -v # should print `10.5.2`
```
   
#### 3. Install dependencies for the app
Install the required dependencies from package.json by running:
```
npm install
```

## How to run the app
To start the app, run the following command:
```
npm run dev
```

The command will start the application in development mode with hot-code reloading, error reporting, and more at the default address http://localhost:3000. It might take a while to render on the initial page
load; be patient and in a few moments you should be able to view and navigate the app.

## How to run tests
To run tests inside the \__tests\__ folder, execute the following command:
```
npm test
```

### Frameworks and libraries
> [!Note]
> The app is configured to work with NextUI. Other frameworks and libraries may be added as needed.

