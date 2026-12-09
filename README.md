# Career Point Hyderabad · Content plan

A one-page content calendar and upload tracker.

## Connect the Google Sheet
1. Upload the schedule Excel file to Google Drive and open it with Google Sheets.
2. File > Share > Publish to web > choose the **Schedule** tab > **Comma-separated values (.csv)** > Publish. Copy the link.
3. In `index.html`, paste that link inside `SHEET_CSV_URL=''` near the bottom and commit.

After that the page reads statuses and Drive links from the Sheet. Every video or PDF link set to "Anyone with the link can view" opens in a player on the page.
