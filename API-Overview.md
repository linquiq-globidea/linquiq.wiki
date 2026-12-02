# API Overview

Auth: Clerk session. Web uses cookies; mobile and external clients send `Authorization: Bearer <Clerk JWT>`.

Base URL:

| Environment | Base |
|---|---|
| Local Web | `http://localhost:3000` |
| Production | `https://linquiq.com` |

All routes below are relative to the `/api` path.

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/files` | List all files, notes, and linqs owned by the current user |
| `GET` | `/api/files/search?q=` | Perform hybrid semantic and keyword search on owned files and linked children |
| `GET` | `/api/files/[file_id]` | Get file metadata and presigned URL for a specific file (owner-checked) |
| `PATCH` | `/api/files/[file_id]` | Update file metadata (e.g., rename a file) |
| `DELETE` | `/api/files/[file_id]` | Delete a file from the database and its associated object in S3 |
| `GET` | `/api/files/url/[file_id]` | Generate a presigned GET URL for temporary access to a file |
| `POST` | `/api/files/urls` | Generate batch presigned GET URLs for multiple file IDs |
| `GET` | `/api/files/content/[file_id]` | Stream the raw file content directly through the server (used for private previews) |
| `POST` | `/api/files/upload-helper` | Get presigned PUT URLs and object keys for secure uploads |
| `POST` | `/api/files/verify` | Confirm S3 object existence, validate bytes/type, and create database entries |
| `POST` | `/api/files/link` | Create a relationship link between existing owned files (e.g., `CONTAINS`, `TRANSCRIPT_OF`) |
| `DELETE` | `/api/files/link` | Remove membership links between files |
| `POST` | `/api/files/connect` | Create a new "Linq" (bundle) and link the provided file IDs to it |
| `POST` | `/api/account/delete` | Completely delete the signed-in user's files, S3 objects, and Clerk account |

## Upload Flow (High Level)

1. **Request URLs:** Client sends a `POST /api/files/upload-helper` request containing an array of file metadata (name, content type, content length).
2. **Upload Bytes:** The server returns temporary S3 PUT URLs. The client uploads the raw file bytes directly to S3 using these URLs.
3. **Verify & Save:** The client sends a `POST /api/files/verify` request with the S3 `keys` and `fileNames`. The server checks the S3 bucket to ensure the files exist and meet size/type constraints, then creates the corresponding records in ArangoDB.

## Notes

- **Secrets:** Keep all secrets (AWS keys, Clerk keys, ArangoDB passwords) in your local `.env` file. These should never be committed to version control.
- **Storage Strategy:** The ArangoDB graph database stores file metadata and relationships (links). The actual file bytes (audio, images, documents) live securely in AWS S3.
- **Cross-Platform Auth:** Mobile and Web platforms must share the same Clerk application and API deployment for authentication to function seamlessly.
- **Database Initialization:** Graph indexes are ensured automatically at server startup via `ensureGraphIndexes()` in `src/db/index.ts`.