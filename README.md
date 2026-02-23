# Minitask (koda-b6-db4)
1. Membuat ERD untuk authentication flow
2. Implementasi SQL untuk ERD yang sudah dibuat
3. Tabel yang dibuat harus memiliki relasi
4. Menggunakan auto increment pasda setiap table
5. Menggunkan constraint pada kolom  yang memerlukan
6. Kumpulkan di repo koda-b6-db4

## ERD Authentication Flow
```mermaid
erDiagram

USER }o--|| IS_VERIFIED : has
USER }o--|{ USER_ROLE : has
USER {
    serial id "PK"
    string email "UNIQUE, NOT NULL"
    string phone "UNIQUE"
    string password_hash
    int status_verified_id "FK, NOT NULL"
}

IS_VERIFIED {
    serial id "PK"
    string status "NOT NULL"
}

ROLE }|--o{ USER_ROLE : has
ROLE {
    serial id "PK"
    int role "NOT NULL"
}

USER_ROLE {
    serial id "PK"
    int user_id "FK"
    int role_id "NOT NULL"
}

```