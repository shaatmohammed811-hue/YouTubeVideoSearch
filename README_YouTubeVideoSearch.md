# YouTube Video Search App

**Course:** Mobile App Development 2  
**Assignment:** Assignment 2 – YouTube Video Search  
**Platform:** Android  
**Language:** Java with XML layouts

## 1. Project Overview

This Android application allows the user to search for YouTube videos by entering a keyword. It uses the **YouTube Data API v3** to retrieve matching video information and displays the results in a scrollable list. The app is for searching and viewing video details only; it does not play or open videos.

## 2. Main Features

- Search using an English or Arabic keyword.
- Display each result's thumbnail, title, description, channel name, and publication date.
- Use `RecyclerView` to display and scroll through search results.
- Load thumbnail images with **Glide**.
- Show a `ProgressBar` while a search is in progress.
- Handle empty search input, no matching results, and network/API errors.

## 3. Technologies and Libraries

- Java and XML
- Android Studio and Android SDK
- YouTube Data API v3
- RecyclerView
- Glide (thumbnail loading)
- Gson (JSON parsing)
- `HttpURLConnection` (API requests)

## 4. Project Structure

- `MainActivity.java` – search interface and user interactions.
- `YouTubeApi.java` – sends the API request and processes the response.
- `Video.java` – model containing video information.
- `VideoAdapter.java` – connects video data to the RecyclerView.
- `ApiConfig.java` – stores the YouTube API key configuration.
- `activity_main.xml` – main screen layout.
- `item_video.xml` – layout for each video result.

## 5. Setup and Run Instructions

1. Install **Android Studio**.
2. Extract the project ZIP file.
3. In Android Studio, select **File → Open** and choose the `YouTubeVideoSearch` project folder (the folder containing `settings.gradle`).
4. Allow Android Studio to complete the Gradle sync. Install any SDK components it requests.
5. Set the Gradle JDK to a compatible installed JDK (JDK 21 is recommended for the included Gradle setup).
6. Create or start an Android emulator, such as Pixel 4, or connect an Android phone with USB debugging enabled.
7. Make sure the emulator/device has internet access.
8. Select the device and press **Run**.

## 6. YouTube API Configuration

The API key is configured in:

`app/src/main/java/com/student/youtubevideosearch/ApiConfig.java`

The project was prepared with the API key supplied in the assignment instructions. If the key is unavailable, restricted, or its quota has been used, create/use an API key in Google Cloud Console, enable **YouTube Data API v3**, and update `ApiConfig.java`.

**Quota note:** YouTube Data API search requests consume quota. If the API reports `Quota exceeded`, wait for the daily quota reset or request additional quota through Google Cloud where available. This is an API quota limitation, not an indication that the search keyword is invalid.

For a public repository, use a key you are authorized to share and apply suitable API restrictions. Do not publish a private or unrestricted key.

## 7. How to Test

1. Enter a known keyword (for example, `Gaza`) and tap **Search**.
2. Check that the results show the thumbnail, title, description, channel, and publication date.
3. Scroll the list to test the RecyclerView.
4. Submit an empty search to test input validation.
5. Search for an unusual keyword to test the no-results message (provided the API request succeeds).
6. Turn off the emulator's internet connection and search to test network-error handling.

A quota-exceeded response should be tested/understood separately from the no-results case because it means the API request was rejected due to quota usage.

## 8. Implementation Notes

Network requests run in a background executor so they do not block the user interface. The response is parsed as JSON with Gson, then the resulting video objects are passed to the RecyclerView adapter. The app requests up to 10 results per search; the API may return fewer.

---

**Note:** The project source is provided for the assignment. Verify Gradle sync and run the app in your own Android Studio environment before submission.
