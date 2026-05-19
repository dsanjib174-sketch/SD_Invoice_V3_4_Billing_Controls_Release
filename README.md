# SD Invoice V3.4 Billing Controls Release

Added:
- Manual entry allowed only for Quotation
- Document description for Invoice / Quotation / Proforma
- Line item description
- Discount enable/disable option
- Discount amount
- Round-off enable/disable
- Final payable amount after discount and round-off
- Print format updated for description, discount, round-off and final total

Build Command:
pip install -r requirements.txt

Start Command:
gunicorn app:app
