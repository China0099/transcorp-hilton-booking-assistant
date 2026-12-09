# transcorp-hilton-booking-assistant
A practice project: an n8n booking assistant for a hotel. Guests submit a Google Form, staff approve each reply by email, and only then is the reply sent to the guest.

## How it works
1. A Google Form writes each booking to a Google Sheet.
2. An n8n workflow picks up the new row and cleans the data.
3. A holiday check calls a public holiday API for Nigeria.
4. An If node flags Suite bookings and long stays.
5. A reply is drafted and sent to staff for approval.
6. Approved replies go to the guest. A separate error workflow emails the owner if a step fails.

## Files
- My workflow 13.json: the main booking workflow
- My workflow 14.json: the error alert workflow
- Project-Summary.pdf: one-page project summary

## Importing into n8n
Open n8n, click Import from file, and choose the .json file. Connect your own Google and Gmail credentials.

*Transcorp Hilton Hotel is a real hotel. This is a practice project and is not an official service.*
