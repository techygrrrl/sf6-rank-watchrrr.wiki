## How it works

This approach uses [AppWrite](https://appwrite.io/), which is a realtime database that can be accessed client-side (from the overlay code) without requiring a server to run. They have a generous free plan and you should be able to support this overlay on the free plan no problem since we are only creating one record (per user's rank tracked, usually 1) in a collection.

This option requires you to configure a project on AppWrite and make the permissions wide open. You do so at your own risk.

## Setup

### AppWrite config

Sign up on [AppWrite](https://appwrite.io/) and perform the following actions:

1. Create a project. Name it `sf6-rank-watchrrr`. Copy the project ID and save it for later.
2. Create a database in your project. Name it `sf6-rank-watchrrr`. Copy the database ID and save it for later.
3. Create a collection. Name it `ranks`. Copy the collection ID and save it for later.

Note that the IDs are generated hex strings, they are not the names we used to create these resources.

### Overlay config

The overlay is available at https://sf6-rank-watchrrr.techygrrrl.stream

The overlay uses the data provided in the URL as query params to connect to your AppWrite project. By default, you would see blank data until you configure the URL.

Do not load it into OBS until everything is working.

![image](https://github.com/user-attachments/assets/6129271d-a4bc-4e61-8675-2e1d38cb3640)

The URL requires the following query params:

- `id`: this is your Street Fighter 6 ID
- `appwrite_project_id`
- `appwrite_database_id`
- `appwrite_collection_id`
- `mode=appwrite`

If you're not sure how to provide query params in a URL, you can use the following tool to help you build the URL: https://l65fvh.csb.app

When you click that CodeSandbox preview URL you'll see the following screen. You'll need to click "Yes, proceed to preview" in order to use this tool. The sandbox is also available here so you can look at the code and see generated preview at the same time: https://codesandbox.io/p/sandbox/l65fvh - I'm not sure why CodeSandbox shows the scary warning for the first URL and not the 2nd one since they both load and execute the code, but that's what it is. 

![image](https://github.com/user-attachments/assets/877c33b3-3798-48d8-bb68-c5498df2899b)

The tool looks like this:

![image](https://github.com/user-attachments/assets/d3f98586-b190-481e-b021-9531425ffab8)

Populate the values you copied and click "Build URL." This should result in 2 URLs being built.

![image](https://github.com/user-attachments/assets/698191c6-9fb1-4f58-828b-bbbdbbf7aba8)



### User script

Load the AppWrite script into your script runner, available at: https://github.com/techygrrrl/sf6-rank-watchrrr/blob/main/scripts/sf6-rank-watchrrr.appwrite.user.js

If you're using ViolentMonkey or another script runner that supports it, you can click "Raw" and it'll automatically prompt you to install it. If your script runner doesn't support this, click the "Copy" button and paste it into a new script.

![image](https://github.com/user-attachments/assets/234c42e4-5e28-4f26-9c3d-949592ab5611)

Once you click, the install screen should open:

![image](https://github.com/user-attachments/assets/3022d0d6-cd37-41fc-afcf-5bc08f67009d)

Now, in the same browser you're logged into the Buckler site in, visit the JSON API version of your profile: `https://www.streetfighter.com/6/buckler/api/en/card/XXXXXXXXX` replacing `XXXXXXXXX` with your profile ID. The tool linked in the overlay config instructions also creates the Buckler URL. While streaming, you'll need to keep this tab open.

#### Add AppWrite values to localStorage

Once the user script is installed, visit the Buckler API card URL linked above, and open the dev tools and visit the Application tab. In the left sidebar of the dev tools, view Storage and click Local storage.

Add the following keys with their respective values:

- `appwrite_collection_id`
- `appwrite_database_id`
- `appwrite_project_id`

The user script does the following things:

- Parses the data from this URL
- Sends it to AppWrite 
- Refreshes after a period of time

In order to connect to AppWrite, these values need to be available for it.

If data is successfully sent, you should see the following in the console:

<img width="832" alt="image" src="https://github.com/user-attachments/assets/bdd053e0-fc55-468f-be4a-409a9c888548">

After a period of time, the data will be re-fetched to keep your rank updated, in which case, if you have "Preserve log" checked, you should also see the refreshing message and the same message again.

<img width="840" alt="image" src="https://github.com/user-attachments/assets/8dc6d139-b5d0-446f-9ffc-a1ac75e50b0b">


## Summary

If you followed the instructions correctly:

- You should have an AppWrite project setup
- You should have the user script installed
- The user script should be sending data to AppWrite
- Your overlay should be connected to AppWrite and be receiving this data in realtime

The user script refreshes the page periodically so as not to abuse the servers. You can adjust this value, or manually refresh it by refreshing the API JSON card page, which will trigger sending the latest data to AppWrite.

If everything was done correctly, you should see your rank reflected in the overlay URL.

![image](https://github.com/user-attachments/assets/47f2d79b-e237-4fb8-b42d-6431103226b8)

Now that you can see it working at the provided URL in your browser, it's now ready to be loaded into OBS. I use the dimensions 660x128.

![image](https://github.com/user-attachments/assets/dba76e6f-f68c-48fa-862c-e58cf1bd018e)

