# Setting up the Discourse connector

**How it connects:** an API key you create in Discourse and type into Savannah. There's no app to register and no settings to add.

## In Discourse

1. Sign in to your forum as an admin.
2. First, create a **dedicated, non-staff user** for Savannah that can see only the categories you want to import.
3. Go to **Admin > Advanced > API keys** (on older Discourse versions, **Admin > API**) and click **New API key**.
4. Give the key a description such as "Savannah", choose **Single user**, pick the dedicated user, and set **Scope** to **Read-only**. Don't use a Global key or the `system` user.
5. Save and copy the key. Discourse only shows it once.

Savannah sends the key and username as the `Api-Key` and `Api-Username` headers, so it can only see the categories that user can see.

The exact names of the Discourse admin menu items haven't been checked against a live forum.

## In Savannah

Go to **Sources > Add > Discourse** and fill in the form.

- **Name:** what you want the source called, for example "Community forum"
- **Discourse URL:** the forum's address, for example `https://forum.example.org`, with no slash at the end
- **Discourse username:** the user you created above
- **Discourse API key:** the key

Click **Add**, then add the categories (and subcategories) to track. Savannah doesn't test the key when you save, so if the category list is empty, check the key and username.

See the [Discourse source](/admin/sources/discourse.html) page for more about using it.
