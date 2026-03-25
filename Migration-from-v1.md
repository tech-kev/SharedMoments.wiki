# Migration from v1

SharedMoments v2 includes a built-in migration tool that transfers your data from v1 (MySQL) to v2 (SQLite).

---

## 1. Prepare Your `docker-compose.yml`

Add the migration environment variables, volumes, and a MySQL service for your v1 database:

```yaml
services:
  sharedmoments:
    image: techkev/sharedmoments
    container_name: sharedmoments
    restart: unless-stopped
    ports:
      - "5001:5001"
    volumes:
      - sm-database:/app/app/database
      - sm-uploads:/app/app/uploads
      - /etc/localtime:/etc/localtime:ro
      - /path/to/v1/uploads:/v1-uploads:ro
      - sm-migration-data:/app/app/migration_data
    environment:
      - SECRET_KEY=your-secret-key
      - MIGRATION_V1_MYSQL_HOST=db
      - MIGRATION_V1_MYSQL_PORT=3306
      - MIGRATION_V1_MYSQL_USER=root
      - MIGRATION_V1_MYSQL_PASS=your-password
      - MIGRATION_V1_MYSQL_DB=sharedmoments
      - MIGRATION_V1_UPLOAD_PATH=/v1-uploads
      - MIGRATION_DRY_RUN=true
    depends_on:
      - db

  db:
    image: mysql:8.2
    container_name: sharedmoments-v1-db
    restart: "no"
    environment:
      MYSQL_ROOT_PASSWORD: your-password
      MYSQL_DATABASE: sharedmoments
      MYSQL_USER: your-user
      MYSQL_PASSWORD: your-password
    volumes:
      - /path/to/v1/db:/var/lib/mysql
      - /etc/localtime:/etc/localtime:ro

volumes:
  sm-database:
  sm-uploads:
  sm-migration-data:
```

Replace `/path/to/v1/uploads` with the path to your v1 upload directory and `/path/to/v1/db` with the path to your v1 MySQL data directory.

---

## 2. Dry Run First

Start with `MIGRATION_DRY_RUN=true` to preview the migration without making any changes:

```bash
docker compose up -d
```

Open `http://your-ip:5001` — you'll see a live migration progress page. After completion, a dry-run report is generated at `/app/migration_data/migration_dry_run_report.txt`.

Review the report to verify everything looks correct. It will look like this:

 ``` SharedMoments v1 → v2 Migration Dry-Run Report
Generated: 2026-03-23T20:53:06.777274

== MySQL Connection ==
Host: db
Port: 3306
Database: sharedmoments
Status: Connected

== v1 Database Tables ==
  bucketlist_items: 20 rows
  feed_items: 240 rows
  filmlist_items: 30 rows
  moments_items: 40 rows
  settings: 10 rows
  Users (from settings): 2 (Lukas, Marie)

== v1 Upload Files ==
  Path: /v1-uploads
  Files: 978
  Size: 4502.7 MB

== Data to Migrate ==
  Settings: 10 entries
  Feed items: 240 entries → Home (listType=1)
  Bucket list: 20 entries → Bucket List (listType=4)
  Film list: 30 entries → Movie List (listType=3)
  Moments: 40 entries → Moments (listType=2)
  Countdown: 1 (from settings) → Countdown (listType=5)

== Transformations ==
  ContentType: picture→image, video→video, gallery→galleryStartWithImage
  ContentURL: ./upload/feed_items/file.jpg → file.jpg (prefix stripped)
  Files sorted into: images/, videos/, music/ by extension
  Relationship status: text mapped to integer ID (1-5)
  Item edition: set to "couples"

== Placeholder Data ==
  User emails: migration_pending_<name>@placeholder.local
  User names: "Migration: <v1_username>" if original name is missing
  These must be updated on the post-migration page before the app is usable.
 ``` 

<p align="center"><img src="https://raw.githubusercontent.com/tech-kev/SharedMoments/refs/heads/main/screenshots/screenshot10.png" width="48%"></p>

---

## 3. Run the Real Migration

Once satisfied with the dry run, set `MIGRATION_DRY_RUN=false` (or remove the variable) and restart:

```bash
docker compose down && docker compose up -d
```

The migration runs automatically on startup. It will:

1. Dump your v1 MySQL data
2. Migrate users (v1 userA/userB become v2 user accounts)
3. Migrate settings (title, relationship status, anniversary, banner, etc.)
4. Migrate all items (feed, bucket list, movie list, moments, countdown)
5. Copy media files from v1 to v2 directory structure

<p align="center"><img src="https://raw.githubusercontent.com/tech-kev/SharedMoments/refs/heads/main/screenshots/screenshot11.png" width="48%"></p>

---

## 4. Post-Migration: Update User Accounts

After migration, you'll be redirected to a review page where you must:

- **Set email addresses** for each migrated user (v1 had no emails)
- **Set passwords** for each user
- **Assign roles** (at least one Admin required)
- **Set language** for all users

<p align="center"><img src="https://raw.githubusercontent.com/tech-kev/SharedMoments/refs/heads/main/screenshots/screenshot12.png" width="48%"> <img src="https://raw.githubusercontent.com/tech-kev/SharedMoments/refs/heads/main/screenshots/screenshot13.png" width="48%"></p>

---

## 5. Cleanup

After completing the migration review, remove all migration-related configuration:

1. Remove all `MIGRATION_*` environment variables
2. Remove the `db` service
3. Remove the `/v1-uploads` volume mount
4. Remove the `sm-migration-data` volume
5. Remove `depends_on: db`

Your cleaned-up `docker-compose.yml` should look like:

```yaml
services:
  sharedmoments:
    image: techkev/sharedmoments
    container_name: sharedmoments
    restart: unless-stopped
    ports:
      - "5001:5001"
    volumes:
      - sm-database:/app/app/database
      - sm-uploads:/app/app/uploads
      - /etc/localtime:/etc/localtime:ro
    environment:
      - SECRET_KEY=your-secret-key

volumes:
  sm-database:
  sm-uploads:
```

Restart the container:

```bash
docker compose down && docker compose up -d
```

---

## Rollback

If something went wrong during migration, you can use the built-in rollback script to reset everything and start fresh. The script deletes the v2 database, all migrated uploads, and the migration status — your v1 data (MySQL + mounted uploads) is **not affected**.

```bash
docker compose exec sharedmoments python rollback_to_v1.py
```

The script will show exactly what will be deleted and ask you to type `ROLLBACK` to confirm. To skip the confirmation prompt, use `--force`.

After the rollback, fix the issue (e.g. correct environment variables) and restart the container to re-run the migration:

```bash
docker compose restart
```