---
title: https://developer.android.com/blog/posts/contact-picker-privacy-first-contact-sharing
url: https://developer.android.com/blog/posts/contact-picker-privacy-first-contact-sharing
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Contact Picker: Privacy-First Contact Sharing

4 min read ![](https://developer.android.com/static/blog/assets/contact_Picker_4392c5da87_SiXoB.webp) 26 Mar 2026 [![View Roxanna Aliabadi Walker's profile](https://developer.android.com/static/blog/assets/roxana_02dc1d3afc_1Q1ceg.webp)](https://developer.android.com/blog/authors/roxanna-walker.md.txt) [Roxanna Aliabadi Walker](https://developer.android.com/blog/authors/roxanna-walker.md.txt) Product Manager, Android Privacy and user control remain at the heart of the Android experience. Just as the photo picker made media sharing secure and easy to implement, we are now bringing that same level of privacy, simplicity, and great user experience to contact selection.

### A New Standard for Contact Privacy

Historically, applications requiring access to a specific user's contacts relied on the broad `READ_CONTACTS` permission. While functional, this approach often granted apps more data than necessary. The new Android Contact Picker, introduced in Android 17, changes this dynamic by providing a standardized, secure, and searchable interface for contact selection.  

This feature allows users to grant apps access only to the specific contacts they choose, aligning with Android's commitment to data transparency and minimized permission footprints.
![](https://developer.android.com/static/blog/assets/picker_204b45fd1e_25er74.webp) ![](https://developer.android.com/static/blog/assets/selection_a612ca8b4b_ZRyIcg.webp)

### How It Works

Developers can integrate the Contact Picker using the `Intent.ACTION_PICK_CONTACTS` intent. This updated API offers several powerful capabilities:

- **Granular Data Requests:** Apps can specify exactly which fields they need, such as phone numbers or email addresses, rather than receiving the entire contact record.
- **Multi-Selection Support:** The picker supports both single and multiple contact selections, giving developers more flexibility for features like group invitations.
- **Selection Limits:** Developers can set custom limits on the number of contacts a user can select at one time.
- **Temporary Access:** Upon selection, the system returns a Session URI that provides temporary read access to the requested data, ensuring that access does not persist longer than necessary.
- **Access to other profiles:**When using this new intent, the interface will allow users to select contents from other user profiles such as a work profile, cloned profile or a private space.
- **Optimized Performance:** The Contact Picker returns a single Uri that allows for collective result querying, eliminating the need to query individual contact Uri separately as required by `ACTION_PICK`. This efficiency further reduces system overhead by utilizing a single `Binder` transaction.

### Backward Compatibility and Implementation

For devices running Android 17 or higher, the system automatically upgrades legacy `ACTION_PICK` intents that specify contact data types to the new, more secure interface. However, to take full advantage of advanced features like multi-selection, developers are encouraged to update their implementation code and utilize the `ContentResolver` to query the returned Session URI.

<br />

Integrate the contact pickerTo integrate the Contact Picker, developers use the `ACTION_PICK_CONTACTS` intent. Below is a code example demonstrating how to launch the picker and request specific data fields, such as email and phone numbers.

```kotlin
// State to hold the list of selected contacts
var contacts by remember { mutableStateOf<List>(emptyList()) }
// Launcher for the Contact Picker intent
val pickContact = rememberLauncherForActivityResult(StartActivityForResult()) {
if (it.resultCode == Activity.RESULT_OK) {
val resultUri = it.data?.data ?: return@rememberLauncherForActivityResult
    // Process the result URI in a background thread
    coroutine.launch {
        contacts = processContactPickerResultUri(resultUri, context)
    }
}
}
// Define the specific contact data fields you need
val requestedFields = arrayListOf(
Email.CONTENT_ITEM_TYPE,
Phone.CONTENT_ITEM_TYPE,
)
// Set up the intent for the Contact Picker
val pickContactIntent = Intent(ACTION_PICK_CONTACTS).apply {
putExtra(EXTRA_PICK_CONTACTS_SELECTION_LIMIT, 5)
putStringArrayListExtra(
EXTRA_PICK_CONTACTS_REQUESTED_DATA_FIELDS,
requestedFields
)
putExtra(EXTRA_PICK_CONTACTS_MATCH_ALL_DATA_FIELDS, false)
}
// Launch the picker
pickContact.launch(pickContactIntent)
```

After the user makes a selection, the app processes the result by querying the returned Session URI to extract the requested contact information.

```kotlin
// Data class representing a parsed Contact with selected details
data class Contact(val id: String, val name: String, val email: String?, val phone: String?)

// Helper function to query the content resolver with the URI returned by the Contact Picker.
// Parses the cursor to extract contact details such as name, email, and phone number
private suspend fun processContactPickerResultUri(
    sessionUri: Uri,
    context: Context
): List<Contact> = withContext(Dispatchers.IO) {
    // Define the columns we want to retrieve from the ContactPicker ContentProvider
    val projection = arrayOf(
        ContactsContract.Contacts._ID,
        ContactsContract.Contacts.DISPLAY_NAME_PRIMARY,
        ContactsContract.Data.MIMETYPE, // Type of data (e.g., email or phone)
        ContactsContract.Data.DATA1, // The actual data (Phone number / Email string)
    )

    val results = mutableListOf<Contact>()

    // Note: The Contact Picker Session Uri doesn't support custom selection & selectionArgs.
    context.contentResolver.query(sessionUri, projection, null, null, null)?.use { cursor ->
        // Get the column indices for our requested projection
        val contactIdIdx = cursor.getColumnIndex(ContactsContract.Contacts._ID)
        val mimeTypeIdx = cursor.getColumnIndex(ContactsContract.Data.MIMETYPE)
        val nameIdx = cursor.getColumnIndex(ContactsContract.Contacts.DISPLAY_NAME_PRIMARY)
        val data1Idx = cursor.getColumnIndex(ContactsContract.Data.DATA1)

        while (cursor.moveToNext()) {
            val contactId = cursor.getString(contactIdIdx)
            val mimeType = cursor.getString(mimeTypeIdx)
            val name = cursor.getString(nameIdx) ?: ""
            val data1 = cursor.getString(data1Idx) ?: ""

            // Determine if the current row represents an email or a phone number
            val email = if (mimeType == Email.CONTENT_ITEM_TYPE) data1 else null
            val phone = if (mimeType == Phone.CONTENT_ITEM_TYPE) data1 else null

            // Add the parsed contact to our results list
            results.add(Contact(contactId, name, email, phone))
        }
    }

    return@withContext results
}
```

Check out the full documentation [here](https://developer.android.com/about/versions/17/features/contact-picker.md.txt).

### Best Practices for Developers

To provide the best user experience and maintain high security standards, we recommend the following:

- **Data Minimization:** Only request the specific data fields (e.g., email) your app needs.
- **Immediate Persistence:** Persist selected data immediately, as the Session URI access is temporary.
Written by:

-

  ## [Roxanna Aliabadi Walker](https://developer.android.com/blog/authors/roxanna-walker.md.txt)

  ###### Product Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/roxanna-walker) ![View Roxanna Aliabadi Walker's profile](https://developer.android.com/static/blog/assets/roxana_02dc1d3afc_1Q1ceg.webp) ![View Roxanna Aliabadi Walker's profile](https://developer.android.com/static/blog/assets/roxana_02dc1d3afc_1Q1ceg.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/1009_ABL_142_A_more_reliable_way_to_add_and_edit_contacts_on_Android_Strapi_b510ec4fc0_ZXfljU.webp) [![View Roxanna Aliabadi Walker's profile](https://developer.android.com/static/blog/assets/roxana_02dc1d3afc_1Q1ceg.webp)](https://developer.android.com/blog/authors/roxanna-walker.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [A more reliable way to add and edit contacts on Android](https://developer.android.com/blog/posts/reliable-way-to-add-and-edit-contacts-android.md.txt)

  [Roxanna Aliabadi Walker](https://developer.android.com/blog/authors/roxanna-walker.md.txt)


  Apps that target the upcoming Android release will no longer be able to directly write to contacts with the WRITE_CONTACTS permission.
  October 21, 2026 6 min read
  - [#Android](https://developer.android.com/blog/topics/android.md.txt)
- ![](https://developer.android.com/static/blog/assets/Android_Photo_Picker_Blogger_60fa0ede59_ZODDpJ.webp) [![View Roxanna Aliabadi Walker's profile](https://developer.android.com/static/blog/assets/roxana_02dc1d3afc_1Q1ceg.webp)](https://developer.android.com/blog/authors/roxanna-walker.md.txt)[![View Prateek Batra's profile](https://developer.android.com/static/blog/assets/default-avatar.DvQ_6oi6_Z1SMg9h.svg)](https://developer.android.com/blog/authors/yacine-rezgui.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [The Embedded Photo Picker](https://developer.android.com/blog/posts/the-embedded-photo-picker.md.txt)

  [Roxanna Aliabadi Walker](https://developer.android.com/blog/authors/roxanna-walker.md.txt), [Yacine Rezgui](https://developer.android.com/blog/authors/yacine-rezgui.md.txt)


  The Embedded Photo Picker: A more seamless way to privately request photos and videos in your app.
  January 27, 2026 8 min read
- ![](https://developer.android.com/static/blog/assets/Strapi_12_28_26_1_c4a6059682_QHttS.webp) [![View Bram Bonné's profile](https://developer.android.com/static/blog/assets/unnamed_36_9de586e13b_Z2f8V4J.webp)](https://developer.android.com/blog/authors/bram-bonne.md.txt)[![View Sebastian Poreba's profile](https://developer.android.com/static/blog/assets/IMG_20260405_130722_dccd84bda6_Z2drvae.webp)](https://developer.android.com/blog/authors/sebastian-poreba.md.txt)[![View Shuaibo Huang's profile](https://developer.android.com/static/blog/assets/unnamed_38_f089ad0c15_2gy4WN.webp)](https://developer.android.com/blog/authors/shuaibo-huang.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Securing Android's network connections for the quantum era](https://developer.android.com/blog/posts/securing-androids-network-connections-for-the-quantum-era.md.txt)

  [Bram Bonné](https://developer.android.com/blog/authors/bram-bonne.md.txt), [Sebastian Poreba](https://developer.android.com/blog/authors/sebastian-poreba.md.txt), [Shuaibo Huang](https://developer.android.com/blog/authors/shuaibo-huang.md.txt)


  We are upgrading Android's network stack to be quantum-resistant to help protect users against future quantum computing threats.
  December 29, 2026 3 min read
  - [#Android Security](https://developer.android.com/blog/topics/android-security.md.txt)
- ![](https://developer.android.com/static/blog/assets/Timed_Garbage_strapi_83efb00db9_19jIPH.webp) [![View Richard Uhler's profile](https://developer.android.com/static/blog/assets/Code_Generated_Image_ca4815efd8_1BGS8B.webp)](https://developer.android.com/blog/authors/richard-uhler.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [How it works: time-based garbage collection triggering](https://developer.android.com/blog/posts/time-based-garbage-collection-triggering.md.txt)

  [Richard Uhler](https://developer.android.com/blog/authors/richard-uhler.md.txt)


  Android is fundamentally changing the way garbage collection is triggered in apps managed by the Android Runtime (ART).
  December 17, 2026 19 min read
  - [#Performance](https://developer.android.com/blog/topics/performance.md.txt)
  - [#Memory](https://developer.android.com/blog/topics/memory.md.txt)
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)