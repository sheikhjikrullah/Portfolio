# Sheikh Jikrullah - Videographer & Video Editor



Static portfolio website for GitHub Pages. It needs no build step or package installation.



## Files



- `index.html` - portfolio site, styles, animations, responsive navigation, YouTube player behavior, and a **View Resume** button linked to Google Docs.



## Publish with GitHub Pages



1. Create a GitHub repository for the site.

2. Upload `index.html` and `README.md` to the repository root and commit the files.

3. In the repository, open **Settings > Pages**.

4. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and `/(root)`, then save.

5. Open the published URL shown in the Pages settings after the deployment completes.



GitHub's current instructions are at <https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site>.



## Updating the site



- The LinkedIn profile URL appears in the contact section and footer of `index.html`.

- The **View Resume** button opens the Google Docs resume. To change its destination, update the button URL in `index.html`.

- Portfolio entries are in the `#grid` section. For a video link change, update both its YouTube `href` and matching `data-id` value.

- The embedded YouTube previews use the official player, start muted, loop, and allow sound for one selected video at a time. They mute and pause when scrolled out of view. Video playback requires an internet connection and can be affected by YouTube or browser restrictions.



## Before publishing



The portfolio displays your phone number, email address, and city for recruiter contact. Review these details before making the repository public.

