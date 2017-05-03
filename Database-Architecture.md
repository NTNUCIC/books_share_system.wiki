# Database Type
sqlite

# Tables
## USER
    - USER_ID text (pk)
    - PASSWORD text
    - USER_NAME text
    - AUTH_LEVEL integer
    - USER_PIC_ID integer

## BOOK
    - BOOK_ID integer (pk)
    - OWNER_ID text
    - BOOK_NAME text
    - BOOK_DESC text
    - BOOK_PIC_ID integer
    - DEPOSIT integer
    - REMARK text
    - BORROW_STATUS integer
    - APPLICANT_ID text

## FILE
    - FILE_ID integer (pk)
    - FILE_NAME text

## WISHING_POOL
    - USER_ID text (pk)
    - BOOK_NAME text
    - REMARK text