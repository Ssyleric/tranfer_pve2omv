# 📂 PVE → OMV transfer script

This bash script automates the transfer of files from local directories on a **Proxmox VE** server (`/serie_music/...`) to a remote NAS mounted through **NFS** (via `/mnt/pve/...`, exported by OMV).

It processes three categories: **Anime**, **Series** and **Music**, with management of the permissions and of the encoding problems, and it generates a detailed report.

---

## 🛠️ Features

- 📁 **Automatic transfer** of the files with `rsync`
- ✅ **Check of the source and destination directories**
- 🔐 **Locking system** to avoid simultaneous runs
- 🧹 **Deletion of the source files** after a successful copy
- 🔧 **Permission settings** (`chmod 777`, `chown 911:911`)
- 🧾 **Transfer report** displayed at the end
- 📝 **Dedicated log for the music** in case of error (`/tmp/rsync_music.log`)

---

## 📂 Directory structure

| Category | Source (PVE) | Destination (OMV via NFS) |
|-----------|--------------------------|----------------------------------|
| Anime     | `/serie_music/anime`     | `/mnt/pve/TVshows/Anime`        |
| Series | `/serie_music/serie` | `/mnt/pve/TVshows/Serie` |
| Music | `/serie_music/music` | `/mnt/pve/Music` |

---

## 🚀 Execution

```bash
bash transfert_anime-music-serie.sh
```

⚠️ If a transfer is already running, the script refuses to run (thanks to a lock file `/tmp/pve2omvtransfert.lock`).

---

## 📆 Dependencies

- `rsync`
- `bash`
- Access to `/mnt/pve/...` (e.g.: NFS mounted from OMV)
- User with read rights on the source folders and write rights on the destination folders

---

## 🛡️ Error handling

- If a source directory is empty or does not exist ➔ information in the report.
- If `rsync` fails (notably on special characters in the music), the errors are logged in:
  
  ```
  /tmp/rsync_music.log
  ```

- The script deletes the source files **only in case of a successful** copy.

---

## 🧹 Automatic cleaning

- The lock file (`/tmp/pve2omvtransfert.lock`) is deleted automatically at the end of the run.
- In case of a sudden stop, it can remain and block the next run: in this case, delete it manually:

  ```bash
  rm -f /tmp/pve2omvtransfert.lock
  ```

---

## 🔄 Run only one category again

To run only the music again, for example:

```bash
bash -c '. ./transfert_anime-music-serie.sh; transfer_files "/serie_music/music" "/mnt/pve/Music" "Musique"'
```

---

## 📝 Possible improvements

- Sending of an e-mail with the report
- Automatic retry of the NFS errors
- Archiving of the logs
- Command-line options to process only one category

---

> File maintained by the Proxmox/OMV user for scheduled transfers.

