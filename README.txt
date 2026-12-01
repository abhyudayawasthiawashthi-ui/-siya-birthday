# Aakriti's birthday website

## Preview
Open `index.html` in a browser. Tap **Play music** to start the original, synthesized birthday tune (browsers block autoplay until a visitor taps).

## Add photos so everyone can see them online
1. Choose up to 3 photos.
2. Copy them into this folder's `assets` folder and name them `photo1.jpg`, `photo2.jpg`, and `photo3.jpg`.
3. In `index.html`, find the three `<label class="photo">` blocks in the Memory lane section.
4. For each block, add an image tag just after its `<span>`:
   `<img src="assets/photo1.jpg" alt="A favourite memory">`
   Use `photo2.jpg` and `photo3.jpg` for the next two.
5. You can remove the `<input type="file"...>` part from each label after adding the image.

The on-page photo picker is only a local preview on the device where a photo is selected; it does not upload photos to the website.

## Publish free with GitHub Pages
1. Sign in to GitHub and create a new **public** repository, for example `siya-birthday`.
2. Upload `index.html`, the `assets` folder (with your photos), and this README.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to show your live website URL.
6. Make a QR code from that exact URL using a reputable free QR-code generator. Test it with your phone before sharing.

You do not need to pay for hosting. Avoid uploading private or sensitive photos; anyone with the public website link may be able to view the page and images.
