The Ringmaster Messaging application leverages modern technologies and services for the backend to deliver a smooth and efficient communication platform. 

Our application uses **MongoDB**, a flexible and scalable NoSQL database that stores data in JSON-like documents, making it an ideal choice for a variety of applications. For real-time, bi-directional communication between users, **Pusher** is utilized. Its efficient message transmission enables the real-time experience of Ringmaster Messaging.

To handle database operations, we use **Prisma**, an open-source, next-generation ORM. It simplifies working with our MongoDB database by generating a type-safe client that abstracts away complexity, making it easy to write efficient and bug-free queries. **Axios**, a popular promise-based HTTP client, is used for making HTTP requests from our server, offering a simple and flexible API for our backend services.

Lastly, for the storage and handling of user-uploaded images, we use **Cloudinary**. It provides a reliable and efficient cloud-based solution, reducing the complexity of managing media assets in your application.

This setup guide will walk you through the process of deploying your own instance of the Ringmaster Messaging application, focusing on the setup and configuration of these essential backend services.

# **Requirements**
The following are necessary to successfully run the project:
* **Node.js**: v18.0.0 or higher
* **Yarn**: v1.22.0 or higher
* **Docker**: v23 or higher

# **Local Project Environment**

## Step 1: **Clone the project locally**

To clone the project repository to your local machine, open a terminal and run:

```sh
git clone https://github.com/mbeps/ringmaster-messaging.git
```

## Step 2: **Install dependencies**

1. Navigate to the root directory of the project:

```sh
cd ringmaster-messaging
```

2. Use Yarn to install the project dependencies:

```sh
yarn install
```

## Step 3: **Set up environment variables**

You will need to set up your environment variables to run the application. Here's a step-by-step guide on how to obtain each one:

### Step 3.1: **Set up MongoDB database**

#### Option 1: **Using Docker for Local Development** (Recommended)

Run the following command from the root of the project to start your MongoDB container:

```sh
docker-compose --env-file .env -f docker/docker-compose.yml up db
```

This command will start a MongoDB container with the settings defined in your `.env` file. 
By default the database string will be: 

```
mongodb://mongo:password@localhost:27017/test?authSource=admin
``` 

By default, the container uses the following credentials:

```
MONGO_INITDB_ROOT_USERNAME=mongo
MONGO_INITDB_ROOT_PASSWORD=password
```

If you wish to use different MongoDB credentials, modify your `.env` file as shown below:

```sh
# For Docker container for development
MONGO_INITDB_ROOT_USERNAME=your_new_username
MONGO_INITDB_ROOT_PASSWORD=your_new_password
```

2. Your local MongoDB instance will be accessible at `mongodb://mongo:password@localhost:27017/test?authSource=admin` or replace `mongo` and `password` with the username and password you've set in your `.env` file.

#### Option 2: **Using MongoDB Atlas**

1. Log in to your MongoDB Atlas account.
2. Click on "Connect" for your cluster.
3. Click on "Connect your application."
4. Copy the connection string and replace `<password>` with your database user password.


### Step 3.2: **Set up session cookie encoding**

The `NEXTAUTH_SECRET` can be any random string. It's used to encode your session cookie. For instance, it can be a UUID:

```sh
NEXTAUTH_SECRET='a1b2c3-d4e5f6-g7h8i9-j0k1l2'
```

### Step 3.3: **Set up GitHub OAuth**

To get the `CLIENT_ID_GITHUB` and `CLIENT_SECRET_GITHUB`:

1. Go to your GitHub account settings.
2. Click on "Developer settings".
3. Click on "OAuth Apps".
4. Click on "New OAuth App" and fill in the required details.
5. After registering, copy the "Client ID" and "Client Secret".

### Step 3.4: **Set up Google OAuth**

To get the `CLIENT_ID_GOOGLE` and `CLIENT_SECRET_GOOGLE`:

1. Go to the Google Cloud Platform Console.
2. Create a new project.
3. From the dashboard, go to "APIs & Services" -> "Credentials".
4. Click on "Create credentials" -> "OAuth client ID".
5. After registering, copy the "Client ID" and "Client Secret".

### Step 3.5: **Set up Cloudinary**

To get the `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME` and `NEXT_PUBLIC_CLOUDINARY_UPLOAD_PRESET`:

1. Log in to your Cloudinary account.
2. Go to "Settings".
3. Copy your "Cloud name" from the Account Details.
4. Go to the "Upload" tab, scroll down to "Upload presets" and click on "Add upload preset". Make sure the `mode` setting is unsigned.
5. Copy the "Upload preset name".

### Step 3.6: **Set up Pusher**

To get the `NEXT_PUBLIC_PUSHER_APP_KEY`, `PUSHER_APP_ID` and `PUSHER_SECRET`:

1. Log in to your Pusher account.
2. Go to "Dashboard".
3. Click on "Create new app".
4. After creating the app, click on "App Keys".
5. Copy the "app_id", "key", and "secret".

After obtaining these variables, open a terminal in the root directory of your project and create a `.env.local` file:

```sh
touch .env.local
```

Open the `.env.local` file and add the variables you obtained

:

```sh
# Access to MongoDB database
DATABASE_URL="<your-mongodb-connection-string>"

# A secret to encode your session cookie
NEXTAUTH_SECRET='<your-secret>'

# Credentials for GitHub OAuth 
CLIENT_ID_GITHUB='<your-github-client-id>'
CLIENT_SECRET_GITHUB='<your-github-client-secret>'

# Credentials for Google OAuth
CLIENT_ID_GOOGLE='<your-google-client-id>'
CLIENT_SECRET_GOOGLE='<your-google-client-secret>'

# For storing images in Cloudinary 
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME='<your-cloudinary-cloud-name>'
NEXT_PUBLIC_CLOUDINARY_UPLOAD_PRESET='<your-cloudinary-upload-preset>'

# For enabling Real-Time messaging
NEXT_PUBLIC_PUSHER_APP_KEY="<your-pusher-app-key>"
PUSHER_APP_ID="<your-pusher-app-id>"
PUSHER_SECRET="<your-pusher-secret>"
```

## Step 4: **Run the Ringmaster Messaging application**

1. With your environment variables set up, you can now run the application. In the root directory of your project, use the following command:

```sh
yarn dev
```

2. The application should now be running at `http://localhost:3000`.

Ensure that you have filled in all the necessary details in the `.env.local` file. Without these, the application will not work as expected.
