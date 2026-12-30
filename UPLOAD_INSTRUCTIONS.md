# Uploading Portrait Assets

The batch zip files (Batches 4-10) are large binary archives (~5MB each, 35MB combined).

## Recommended ways to add them
1. Download the combined zip from this conversation: HARD-CAM-Portraits-Batches-4-to-10.zip
2. On GitHub: go to the repo → Add file → Upload files, then drag the individual batch zips or the combined archive.
3. Or use Git locally:
   ```bash
   git clone https://github.com/ccrbrad-cell/hard-cam-portraits.git
   # extract or copy the portrait PNGs into the desired folder structure
   git add .
   git commit -m "Add portrait batches 4-10"
   git push
   ```

Exact master filenames are preserved inside each batch zip under a portraits/ folder.
