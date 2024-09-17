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

![image](https://github.com/user-attachments/assets/6129271d-a4bc-4e61-8675-2e1d38cb3640)

The URL requires the following query params:

- `id`: this is your Street Fighter 6 ID
- `appwrite_project_id`
- `appwrite_database_id`
- `appwrite_collection_id`
- `mode=appwrite`

If you're not sure how to provide query params in a URL, you can use the following tool to help you build the URL: https://l65fvh.csb.app
