# Metadata-Extraction-using-ExifTool-log2timeline-and-Hidden-Data-Search-using-Steganography-Tools
## NAME: SWARNA PRIYA S
## REG.NO: 21225040447
## DATE: 02.12.2026
## AIM:
To extract metadata, perform timeline analysis, and search for hidden data using forensic tools like ExifTool, log2timeline, and steganography detection tools.
## REQUIREMENTS
- **Operating System:** Kali Linux (preferred) or any Linux distro with forensic tools
- **Tools:**
     -  ExifTool – For metadata extraction
     -  plaso/log2timeline – For timeline analysis
- **Steganography tools:** steghide, zsteg, binwalk
- **Test Data:** Image, video, and document files (some with embedded hidden data)
## ARCHITECTURE DIAGRAM
```mermaid
flowchart TD
    A[Sample Files - Images, Videos, Documents] --> B[Metadata Extraction with ExifTool]
    B --> C[Event Timeline Creation with log2timeline]
    C --> D[Hidden Data Search with Steganography Tools]
    D --> E[Evidence Analysis and Documentation]
```
## DESIGN STEPS:
### Step 1:
Use exiftool to extract metadata from files such as images, documents, and videos.

### Step 2:
Use log2timeline and plaso to create and analyze event timelines from system logs and file metadata.

### Step 3:
Apply steganography detection tools like steghide, zsteg, or binwalk to uncover hidden data in media files.

## PROGRAM:
| Step | Action                  | Tool                 | Output                           |
| ---- | ----------------------- | -------------------- | -------------------------------- |
| 1    | Extract file metadata   | ExifTool             | Metadata fields, GPS, timestamps |
| 2    | Generate event timeline | log2timeline / plaso | CSV/HTML timeline                |
| 3    | Search for hidden data  | steghide / binwalk   | Extracted hidden files           |
| 4    | Document findings       | Manual report        | Investigation record             |


## OUTPUT:
### A. Using ExifTool – for file metadata
- **Install:**
```bash
sudo apt update
sudo apt install exiftool -y
```
- **Extract metadata from a file:**
```bash
exiftool image.jpg
```
- **Batch process a folder:**
```bash
exiftool -r /path/to/folder
```
- **Useful flags:**
  
- ```-G: Show metadata group```

- ```-time:all: Show only timestamps```

- ```-GPSLatitude -GPSLongitude: Extract GPS data```



### install log2timeline
```
sudo apt install plaso -y
```

```
sudo apt install steghide -y
```
- **Embed data**
```
steghide embed -cf /home/kali/Downloads/wallpaper.jpg -ef /home/kali/Downloads/secret.txt
```


- **Extract hidden data:**
```
steghide extract -sf hidden.jpg

```


### Using binwalk – for file analysis
```bash
sudo apt install binwalk -y
binwalk suspicious.jpg
```
```bash
binwalk /home/kali/Downloads/wallpaper.jpg
```
## OUTPUT:

<img width="947" height="320" alt="Screenshot 2026-12-02 110938" src="https://github.com/user-attachments/assets/e93f6bf9-104c-467d-a25c-3be210f50a55" />
<img width="367" height="193" alt="Screenshot 2026-12-02 161101" src="https://github.com/user-attachments/assets/283ce85c-4559-48ac-bff3-0d508ab96150" />
<img width="950" height="1101" alt="Screenshot 2026-12-02 161656" src="https://github.com/user-attachments/assets/f9a88331-d2bc-43a3-96f3-608ab0f19ab9" />
<img width="957" height="1133" alt="Screenshot 2026-12-02 161717" src="https://github.com/user-attachments/assets/836369dd-35f0-4ca3-8c96-49843dacc77a" />
<img width="951" height="1121" alt="Screenshot 2026-12-02 161733" src="https://github.com/user-attachments/assets/65e4ed50-7c4f-46cc-908f-2157e8eddd4a" />
<img width="961" height="1187" alt="Screenshot 2026-12-02 161748" src="https://github.com/user-attachments/assets/5ddfa07a-6dd8-4784-aa7c-e042e14516d0" />


## RESULT:
Metadata was successfully extracted, timeline analysis was completed, and hidden data was identified using steganography tools.
