TABLETURN – CLIENT QUESTION LIST

Client: Shree Annapoorna Foods Pvt. Ltd.  
Project: Restaurant Ordering and Kitchen Management System  
Release: 1.0  
Document Purpose: Clarification of requirements and source-data inconsistencies
-------------------------------------------------------------------------------------------------------------------------------------------------------------------
A. BRD – REQUIREMENT CLARIFICATIONS
-------------------------------------------------------------------------------------------------------------------------------------------------------------------
>>>1. Menu Item Language

      Reference: BRD – Sections 6, 7.2 (R5), and 15 (Open Point 5)

      Should the kitchen screens display item names in Tamil, English, or both (Tamil with English in brackets)? Is Tamil language support required in Release 1.0?

>>>2. Table QR Order Confirmation

      Reference: BRD – Section 7.3 (R13), Section 15 (Open Point 1)

      When a customer places an order through the table QR code, should it go directly to the kitchen or first reach the captain for verification and confirmation?

>>>3. Table QR Payment Process

      Reference: BRD – Sections 5.2, 7.3 (R13), and 15 (Open Point 2)

      How should customers pay for table QR orders: at the counter, through the captain, or both? Who is responsible for recording the payment mode?

>>>4. Blank Outlet Prices

      Reference: BRD – Sections 8 and 15 (Open Point 3)

      In the menu master, what does a blank price for an outlet indicate? Does it mean the item is unavailable at that outlet, or is the price missing and needs confirmation?

>>>5. Uncollected Tokens

      Reference: BRD – Sections 7.4 (R17–R20) and 15 (Open Point 4)

      What should happen when a customer does not collect an order after its token is marked ready? Should the token remain displayed, or should it be marked as uncollected after a specified time?

>>>6. Central Kitchen Display

      Reference: BRD – Sections 2 and 15 (Open Point 6)

      Does the Guindy central kitchen require a kitchen display screen in Release 1.0? If yes, what information and order details should it display?

>>>7. Token-Ready Sound Notification

      Reference: BRD – Section 7.4 (R21)

      When an order becomes ready, should the notification sound play only once or repeat until the customer collects the order?

>>>8. Multiple QR Orders at the Same Table

      Reference: BRD – Section 7.3 (R12–R13)

      If multiple customers place orders through the QR code at the same table, should these be treated as separate orders or combined under one table order until the captain closes the table?

----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
B. MENU MASTER EXCEL – DATA CLARIFICATIONS
--------------------------------------------------------------------------------------------------------------------------------------------------------------------
>>>9. Duplicate Item Codes

      Reference: Menu Master Excel – MENU_MASTER sheet (ITEM_CODE and ITEM_NAME columns); BRD Section 8

      Some item codes appear to be associated with different item names. Can the client provide the correct and unique item codes for these entries?

>>>10. Duplicate Item Names and Spelling Differences

       Reference: Menu Master Excel – MENU_MASTER sheet (ITEM_NAME column); BRD Section 8

      Some dishes appear more than once with differences in spelling or capitalization. Which spelling should be treated as the standard item name?

>>>11. Zero Prices

       Reference: Menu Master Excel – MENU_MASTER sheet (RATE_TNR to RATE_OMR columns)

      What does a zero price indicate? Does it mean the item is free, unavailable at that outlet, or an incorrect data entry?

>>>12. Missing GST Values

       Reference: Menu Master Excel – MENU_MASTER sheet (GST% column); BRD Sections 8 and 11

       Some menu entries have blank GST values, and the BRD mentions that certain 18% entries may be incorrect. Can the client confirm the correct GST rates for these items?

>>>13. Kitchen Station Names

      Reference: Menu Master Excel – MENU_MASTER sheet (KITCHEN column); BRD Sections 7.2 and 8

      The kitchen station names have inconsistent formats, such as Tawa, DOSA TAWA, and Dosa Counter. Can the client provide an approved list of kitchen station names and the correct item-to-station mapping?

>>>14. Item Sale Timings

      Reference: Menu Master Excel – MENU_MASTER sheet (TIMING column); BRD Sections 7.2 and 8; Business Rule 2

      The sale timings use different formats, such as BF, 7–11, Breakfast, and blank values. Can the client confirm the correct sale slots for entries that cannot be mapped clearly?

>>>15. Combo Item Details

       Reference: Menu Master Excel – MENU_MASTER sheet (COMBO_ITEMS column); BRD Section 7.2 (R8), Business Rule 3

      Can the client confirm the exact components of each combo and the kitchen station responsible for preparing each component, especially where item names differ?

>>>16. Daily Item Limits

      Reference: Menu Master Excel – MENU_MASTER sheet (DAILY_LIMIT column); BRD Sections 7.6 and 8; Business Rule 6

      The daily limits appear in different formats, such as 100/day, 60 per outlet, and TNR 150 with other outlets 80. Can the client confirm the exact numerical daily limit for each item at each outlet?

>>>17. Active and Inactive Items

      Reference: Menu Master Excel – MENU_MASTER sheet (ACTIVE column) and Notes sheet; BRD Section 8

      The Notes sheet mentions that the ACTIVE column has not been updated since Diwali. Can the client provide the latest list of active and inactive menu items for all outlets?

-------------------------------------------------------------------------------------------------------------------------------------------------------------------
C. DOCUMENT FORMATS – SLIP AND REPORT CLARIFICATIONS
-------------------------------------------------------------------------------------------------------------------------------------------------------------------
>>>18. Day Close Sheet in Release 1.0

      Reference: Annapoorna Document Formats PDF – Page 3; BRD Sections 5.1 and 9

      The BRD mentions two printed formats: Token Slip and Kitchen Ticket. However, the document formats PDF also includes a Day Close Sheet. Should the Day Close Sheet be included in Release 1.0?

>>>19. Individual Item Prices on Token Slip

       Reference: Annapoorna Document Formats PDF – Page 1; BRD Section 9

       The sample Token Slip includes individual item rates and amounts. Should these details appear on every token slip, or are item names, quantities, and the total amount sufficient?

>>>20. Time-Ready Entry on Kitchen Ticket

       Reference: Annapoorna Document Formats PDF – Page 2; BRD Section 9

      The sample Kitchen Ticket contains a "Time Ready" field, but the BRD only mentions cook initials. Should kitchen staff manually record the ready time on the printed ticket?

>>>21. Cancellation Details on Day Close Sheet

        Reference: Annapoorna Document Formats PDF – Page 3; BRD Section 7.7 (R31) and Business Rule 7

        Should the Day Close Sheet also include cancellation reasons and cancellation amounts, as required in the BRD's daily outlet summary?

>>>22. AC Hall Bill Handling

       Reference: Annapoorna Document Formats PDF – Page 3; BRD Sections 4, 5.2, and 7.7

       The BRD requires every AC hall order to be billed, while payment collection and GST invoicing are outside the scope of Release 1.0. What workflow should be followed to ensure every AC hall order is recorded in the existing billing system and reconciled with TableTurn?


CLOSING NOTE

These questions are prepared to clarify requirements, resolve menu master data inconsistencies, and confirm the expected document formats before implementation.

Client responses and agreed decisions should be recorded in the project decision log for future reference.

Prepared for: TableTurn Project Team  
Document:Client Clarification List – Release 1.0
